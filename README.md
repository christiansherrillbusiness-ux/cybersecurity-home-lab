# Cybersecurity Home Lab

A segmented virtual lab for practicing attack and defense. A pfSense firewall splits the lab into attacker, vulnerable-target and SIEM networks; Kali Linux attacks the targets while Wazuh collects agent, syslog and firewall logs and detects the activity.

![Attack and detection](screenshots/p5-attack/p5-06-attack-and-alert.png)

---

## Overview

I built this lab to practice the full loop of security operations: deploy and segment infrastructure, attack it, and prove the attack was detected. Everything runs in VirtualBox on my desktop, and every step is documented with screenshots.

**What the lab demonstrates**
- Network segmentation with pfSense (3 isolated segments, per-segment firewall rules, DHCP, static mappings)
- SIEM deployment with Wazuh (agent, syslog and firewall log ingestion)
- Reconnaissance with Nmap and attacks with Hydra (SSH brute force) and DVWA (SQL injection)
- Detection engineering: diagnosing a log pipeline failure and writing a custom Wazuh decoder and rule
- Technical documentation

---

## Architecture

![Network Diagram](diagrams/network-diagram.png)

### Host
| Component | Spec |
|---|---|
| CPU | AMD Ryzen 7 5800X (8 cores / 16 threads, 4.30 GHz) |
| RAM | 64 GB |
| GPU | NVIDIA GeForce RTX 5070 (12 GB) |
| Storage | Samsung 990 Pro 2 TB NVMe SSD, WD Black SN850X 1 TB NVMe SSD, Samsung 870 EVO 1 TB SATA SSD, WD 1 TB HDD |
| VM storage | Dedicated Samsung 990 Pro (separate from the Windows drive); ISOs and backups on secondary drives |
| OS | Windows 11 Pro 26H2 (64-bit) |
| Hypervisor | Oracle VirtualBox 7.2.22 |

### Network Segments
| Segment | Subnet | Gateway | Purpose |
|---|---|---|---|
| ATTACK | 10.10.20.0/24 | 10.10.20.1 | Attacker machine |
| VULN | 10.10.10.0/24 | 10.10.10.1 | Intentionally vulnerable targets (no internet) |
| CORP | 10.10.30.0/24 | 10.10.30.1 | SIEM and simulated corporate network |

All lab segments are VirtualBox **Internal Networks**. Only pfSense's WAN adapter uses NAT; no lab machine has a NAT or Bridged adapter.

### Machines
| Machine | OS / Version | IP | RAM / vCPU | Role | Key Services |
|---|---|---|---|---|---|
| pfSense | pfSense CE 2.9.2 | .1 on each segment, WAN 10.0.2.15 | 2 GB / 1 | Firewall / router | Firewall, DHCP, remote syslog |
| Kali | Kali Linux 2026.3 | 10.10.20.100 (DHCP) | 8 GB / 4 | Attacker | Nmap, Hydra, Firefox |
| Ubuntu + DVWA | Ubuntu Server 26.04.1 | 10.10.10.30 | 4 GB / 2 | Web target | Apache 2.4, MariaDB, OpenSSH, DVWA, Wazuh agent |
| Metasploitable 2 | Ubuntu 8.04 | 10.10.10.40 | 1 GB / 1 | Legacy target | 23 open services; syslog → Wazuh |
| Wazuh | Wazuh 4.14.11 OVA (Amazon Linux 2023) | 10.10.30.20 | 8 GB / 4 | SIEM | Manager, indexer, dashboard |

Static IPs are assigned with **pfSense DHCP static mappings** (MAC → IP), so addresses stay fixed across reboots.

### Firewall Rules
| Interface | Action | Protocol | Source | Destination | Purpose |
|---|---|---|---|---|---|
| ATTACK | Pass | Any | ATTACK subnets | Any | Attack simulation (default LAN rule) |
| VULN | Pass | TCP/UDP | VULN subnets | 10.10.30.20 : 1514–1515 | Wazuh agent traffic |
| VULN | Pass | UDP | VULN subnets | 10.10.30.20 : 514 | Syslog to Wazuh |
| VULN | ~~Pass~~ *(disabled)* | Any | VULN subnets | Any | Temporary internet for setup, disabled after build |
| VULN | Block (default deny) | Any | VULN subnets | Any | Contain vulnerable hosts |
| CORP | Pass | Any | CORP subnets | Any | SIEM updates and outbound |

pfSense sends its own firewall events to Wazuh over **syslog UDP 514**.

---

## Setup Process

Full screenshot set: [`screenshots/`](screenshots/)

### 1. Host and VirtualBox
Enabled AMD-V (SVM Mode) in the BIOS, installed VirtualBox 7.2.22, and set the default machine folder to the dedicated 990 Pro SSD.

### 2. pfSense firewall
- Created the VM with **4 adapters**: NAT (WAN) plus Internal Networks ATTACK, VULN and CORP, all using virtio-net.
- Installed pfSense CE, assigned the interfaces from the console, and set each LAN-side interface's IP and DHCP range (.100–.200).
- Finished configuration from Kali's browser: setup wizard, renamed interfaces (ATTACK / VULN / CORP), unchecked *Block private networks* and *Block bogon networks* on WAN (WAN sits behind VirtualBox NAT), and added the firewall rules above.

![VULN firewall rules](screenshots/p2-kali/p2-13-rules-vuln.png)

### 3. Kali Linux
Imported the official Kali VirtualBox image, attached it to ATTACK only, updated it, and verified it reached all three pfSense gateways.

### 4. Wazuh SIEM
- Imported the Wazuh 4.14.11 OVA (4 vCPU, 8 GB RAM, 50 GB disk) and moved its adapter from the default Bridged mode to Internal Network CORP, so the SIEM never touches the home network.
- Reserved 10.10.30.20 with a DHCP static mapping and changed the default console password.
- Added a syslog listener (UDP 514) in `ossec.conf`, restricted to pfSense and the VULN subnet. Config: [`configs/wazuh/ossec-syslog-remote.xml`](configs/wazuh/ossec-syslog-remote.xml)

### 5. Targets
- **Ubuntu Server + DVWA:** installed Apache, MariaDB and PHP, deployed DVWA, and installed the Wazuh agent (enrolled over SSH from Kali). Added Apache's access log to the agent so web attacks are visible. Config: [`configs/wazuh/ubuntu-agent-apache.xml`](configs/wazuh/ubuntu-agent-apache.xml)
- **Metasploitable 2:** attached to VULN only (Intel PRO/1000 adapter, since it is too old for virtio) and forwarded syslog to Wazuh. Config: [`configs/metasploitable/syslog.conf`](configs/metasploitable/syslog.conf)
- **Isolation:** disabled the temporary internet rule and confirmed VULN hosts can no longer reach the internet.

![Wazuh agent active](screenshots/p3-wazuh/p3-05-wazuh-agents-active.png)

---

## Scanning

**Host discovery:** `nmap -sn 10.10.10.0/24` found 3 live hosts: pfSense (.1), Ubuntu (.30), Metasploitable (.40). → [`scans/discovery.txt`](scans/discovery.txt)

**Service scan:** `sudo nmap -sV 10.10.10.30,40` → [`scans/first_scan.txt`](scans/first_scan.txt)

| Target | Open ports | Notable findings |
|---|---|---|
| Ubuntu + DVWA (.30) | 2 | OpenSSH 10.2p1, Apache 2.4.66 |
| Metasploitable 2 (.40) | 23 | vsftpd 2.3.4 (known backdoor), Telnet, rsh/rexec, root bindshell on 1524, UnrealIRCd, Samba, MySQL 5.0, PostgreSQL 8.3, VNC |

![Nmap service scan](screenshots/p5-attack/p5-02-nmap-services.png)

---

## Detection Tests

### Test 1: SSH brute force

**Attack:** Hydra against the `ubuntu` account on the Ubuntu target, from Kali, using a 20-password wordlist ([`scans/passwords.txt`](scans/passwords.txt)).

```bash
hydra -l ubuntu -P passwords.txt ssh://10.10.10.30 -t 4
```

**Detection:**
| Rule | Level | Description |
|---|---|---|
| 5760 | 5 | sshd: authentication failed (one per attempt) |
| 2502 | 10 | syslog: User missed the password more than one time |

The alert detail identifies the source (`data.srcip: 10.10.20.100`, Kali) and the targeted user (`data.dstuser: ubuntu`).

![Wazuh brute-force alerts](screenshots/p5-attack/p5-04-wazuh-alerts.png)
![Alert detail](screenshots/p5-attack/p5-05-wazuh-alert-detail.png)

### Test 2: SQL injection (DVWA)

**Attack:** UNION-based SQL injection on DVWA's SQL Injection page (security level Low):

```
1' UNION SELECT user, password FROM users#
```

The query dumped every DVWA username with its **unsalted MD5 password hash**.

![DVWA SQL injection](screenshots/p5-attack/p5-07-dvwa-attack.png)

**Detection:** rule **31106** (level 6), *"A web attack returned code 200 (success)."* Wazuh flagged the payload in Apache's access log, and the HTTP 200 marks it as a **successful** attack, not just an attempt.

![Wazuh SQL injection alert](screenshots/p5-attack/p5-07b-wazuh-sqli-alert.png)

### Test 3: Firewall containment

With the VULN internet rule disabled, Ubuntu's outbound traffic (for example, update checks to Canonical servers) is blocked by pfSense, and every block shows up in Wazuh through the custom pfSense rule (see Challenge 3).

![pfSense blocks in Wazuh](screenshots/p3-wazuh/p3-07-pfsense-logs-in-wazuh.png)

**Takeaway:** each attack was visible in the SIEM within seconds, from three different log sources: a host agent (SSH), a web server log (SQL injection) and the firewall (egress blocks).

---

## Challenges

| # | Problem | Diagnosis | Fix |
|---|---|---|---|
| 1 | pfSense VM failed to start | Hardware virtualization was disabled in firmware; Task Manager showed *Virtualization: Disabled* | Enabled **SVM Mode** in the BIOS; confirmed *Virtualization: Enabled* |
| 2 | pfSense installer looped `sleep: Device not configured` after reboot | The install ISO was ejected while the installer was still running from it | Powered off and set the boot order to **Hard Disk first**; the VM booted from the completed install |
| 3 | pfSense firewall logs never appeared in Wazuh | See below | Wrote a custom Wazuh decoder and alert rule |

### Challenge 1: AMD-V disabled

```
Not in a hypervisor partition (HVP=0) (VERR_NEM_NOT_AVAILABLE).
AMD-V is disabled in the BIOS (or by the host OS) (VERR_SVM_DISABLED).
Result Code: E_FAIL (0x80004005)
```

### Challenge 2: Installer hang after ejecting the ISO
![pfSense installer loop](screenshots/challenges/challenge-2-installer-hang.png)
![Boot order fix](screenshots/challenges/challenge-2-boot-order-fix.png)

### Challenge 3: pfSense firewall logs not reaching Wazuh

Remote syslog was configured, but searches for pfSense events in Wazuh returned nothing.

![No results](screenshots/challenges/challenge-3-no-results-pfsense.png)

**Troubleshooting, step by step:**
1. **Listener:** `ossec.log` showed *"Listening on port 514/UDP (syslog)"*. ✅
2. **Firewall:** pfSense's own log showed the blocked traffic. ✅
3. **Format:** pfSense was sending BSD (RFC 3164) syslog. ✅
4. **Arrival:** enabled `logall` and found the raw `filterlog` lines in `archives.log`, so logs were arriving but producing no alerts.
5. **Root cause:** `wazuh-logtest` showed the pre-decoder reading `filterlog[pid]:` as the **hostname**, because pfSense's BSD syslog omits the hostname field. No program name meant **no decoder matched**.

![Logtest: no decoder](screenshots/challenges/challenge-3-logtest-no-decoder.png)

**Fix:** wrote a custom decoder that matches pfSense's `filterlog` CSV format and extracts the interface, action, direction, protocol, source and destination, plus an alert rule for blocked traffic (IDs 100100–100101). The first version used an anchored pattern that still didn't match; loosening it fixed that. Verified with `wazuh-logtest` before restarting the manager.

![Logtest: fixed](screenshots/challenges/challenge-3-logtest-fixed.png)

Configs: [`configs/wazuh/local_decoder.xml`](configs/wazuh/local_decoder.xml), [`configs/wazuh/local_rules.xml`](configs/wazuh/local_rules.xml)

---

## Next Steps

- [ ] Add a Windows Server domain controller (Active Directory, DNS) on CORP
- [ ] Add a domain-joined Windows endpoint with Sysmon and the Wazuh agent
- [ ] Simulate AD attacks (password spraying, Kerberoasting) and build detections
- [ ] Exploit Metasploitable services (for example vsftpd 2.3.4) and tune Wazuh rules
- [ ] Tune noisy alerts (Metasploitable broadcast blocks, rootcheck)

---

## Repo Structure

```
├── README.md
├── diagrams/      network diagram (.png + .drawio source)
├── configs/       Wazuh decoder, rules and syslog configs; Metasploitable syslog
├── scans/         Nmap output and the brute-force wordlist
└── screenshots/   setup, attack and detection evidence, organized by phase
```

> **Safety note:** vulnerable machines are isolated on internal-only networks with no internet or home-network access. All attacks were run only against machines I own, inside this lab.
