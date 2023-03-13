# Writeup 02 — Port Scanning & Service Enumeration
**Project: Ghost in the Network**

---

## Objective

With the target IP confirmed, the next step was a comprehensive port scan to map every open port and identify exactly what service and version is running on each. This is the most information-dense phase of a network assessment — the output directly determines which vulnerabilities to research and which attack paths to pursue.

---

## Why -p- Matters

By default Nmap scans only the top 1,000 most common ports. On a hardened production server that might be fine. But on an assessment, running only the default scan risks missing services on non-standard ports — a web app on 8080, an admin panel on 9090, a backdoor on 6200. The `-p-` flag scans all 65,535 TCP ports. It takes longer but ensures nothing is missed.

---

## Full TCP Scan

```bash
nmap -sV -sC -O -p- 192.168.56.101 -oN nmap_full.txt
```

**Flags explained:**
- `-sV` — service version detection: queries each open port to identify the exact software and version
- `-sC` — default script scan: runs Nmap's NSE scripts for common checks (banner grabbing, auth detection, vulnerability hints)
- `-O` — OS fingerprinting: attempts to identify the OS from TCP/IP stack characteristics
- `-p-` — scan all 65,535 TCP ports
- `-oN nmap_full.txt` — save output in normal format

**Results — open ports:**

| Port | Service | Version | Risk |
|------|---------|---------|------|
| 21/tcp | FTP | vsftpd 2.3.4 |  Critical — known backdoor |
| 22/tcp | SSH | OpenSSH 4.7p1 |  Medium — very old |
| 23/tcp | Telnet | Linux telnetd |  High — plaintext protocol |
| 25/tcp | SMTP | Postfix smtpd |  Medium |
| 80/tcp | HTTP | Apache 2.2.8 |  Medium — outdated |
| 139/tcp | SMB | Samba 3.X-4.X |  High — null sessions |
| 445/tcp | SMB | Samba 3.0.20-Debian |  High — known RCE |
/tcp | MySQL | 5.0.51a |  Medium |
/tcp | PostgreSQL | 8.3.0-8.3.7 |  Medium |
/tcp | IRC | UnrealIRCd |  High — known backdoor |

OS detection: Linux 2.6.9–2.6.33 — kernel from 2004–2009 era.

---

## Reading the Results

The first thing I do after a scan like this is look at the version numbers with fresh eyes — not just "what services are running" but "what year is this software from."

- **vsftpd 2.3.4** — immediately recognised as a version with a known backdoor. This was the primary target from the moment I saw it.
- **OpenSSH 4.7p1** — released in 2007. 16 years old at the time of this test.
- **Apache 2.2.8** — released in 2008. EOL since 2018.
- **Samba 3.0.20** — released around 2007. Has a documented username map script RCE (CVE-2007-2447).
- **MySQL 5.0.51a** — released 2007. EOL since 2012.

Every single service on this machine is end-of-life software with years of unpatched CVEs. The attack surface is enormous — the challenge was choosing the most direct path, not finding a vulnerability.

---

## NSE Script — VSFTPd Backdoor Confirmation

After spotting vsftpd 2.3.4 in the full scan, I ran the specific NSE script to confirm the backdoor before touching Metasploit:

```bash
nmap -sV -p 21 --script=ftp-vsftpd-backdoor 192.168.56.101
```

Output:
```
| ftp-vsftpd-backdoor:
| VULNERABLE:
| vsFTPd version 2.3.4 backdoor
| State: VULNERABLE (Exploitable)
| IDs: CVE:CVE-2011-2523
| Description: vsFTPd 2.3.4 shipped with a backdoor that opens
| a shell on port 6200/tcp when triggered.
```

**VULNERABLE (Exploitable)** — confirmed without opening Metasploit, without sending a single exploit payload. The NSE script is a safe probe that checks for the vulnerability signature without triggering it.

---

## Priority Attack Paths Identified

After the full scan, three paths were prioritised:

1. **VSFTPd 2.3.4 backdoor (port 21)** — unauthenticated RCE, root shell directly. Primary target.
2. **Samba 3.0.20 (ports 139/445)** — username map script RCE (CVE-2007-2447). Backup path.
3. **SMB null sessions** — unauthenticated enumeration for user lists and share access.

The VSFTPd path was chosen first — CVSS 10.0, zero credentials required, root shell in one command.

---

## Fix

The fix for every finding in this phase is the same: **patch management**.

- Replace vsftpd 2.3.4 with vsftpd 3.0.5 or use SFTP-only via OpenSSH
- Disable Telnet, replace with SSH
- Update Samba to 4.x current release
- Upgrade the entire OS — Linux 2.6.24 is 15 years out of date
- Firewall all non-essential ports at the network perimeter
- Implement a patch management programme with maximum 30-day patch windows for critical CVEs

---

_@kayShahbaaz (kayn0x)_