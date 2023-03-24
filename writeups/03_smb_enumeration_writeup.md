# Writeup 03 — SMB Enumeration
**Project: Ghost in the Network**

---

## Objective

With Samba running on ports 139 and 445, the next step was to see what information was available without any credentials. Older Samba configurations allow "null sessions" — unauthenticated SMB connections that can return usernames, share listings, OS information, and group memberships. enum4linux automates this entire process.

---

## What Are SMB Null Sessions?

A null session is an anonymous, unauthenticated connection to the IPC$ share on a Windows or Samba server. Historically this was used for legitimate inter-process communication on Windows networks. By default, older Samba versions (3.x) allow it — modern configurations disable it.

When null sessions are enabled, an attacker can:
- Enumerate all local usernames via RID cycling
- List available SMB shares
- Query OS and domain information
- Enumerate local groups and their members

All of this without a single credential.

---

## enum4linux — Full Enumeration

```bash
enum4linux -a 192.168.56.101 | tee enum4linux_out.txt
```

The `-a` flag runs all enumeration checks: shares, users, groups, OS info, password policy, and RID cycling.

---

## What It Returned

### OS Information
```
[+] Got OS info via SMB: Unix (Samba 3.0.20-Debian)
```
Samba 3.0.20 — EOL, multiple documented CVEs including CVE-2007-2447 (username map script RCE).

### User Enumeration via RID Cycling
```
user:[root] rid:[0x1f4]
user:[daemon] rid:[0x1f5]
user:[msfadmin] rid:[0x3e8]
user:[postgres] rid:[0x3ea]
user:[user] rid:[0x3ec]
```

Five usernames recovered with no credentials. RID cycling works by iterating through Relative Identifier (RID) numbers — each user and group account has a unique RID, and enum4linux requests each one until it gets a response or hits the end of the range.

This user list is directly useful for:
- Targeted brute force against SSH (port 22) or Telnet (port 23)
- Knowing which service accounts exist for privilege escalation planning
- Identifying high-value targets (root, postgres — both database/system level)

### Share Enumeration
```
//192.168.56.101/tmp Mapping: OK Listing: OK
//192.168.56.101/print$ Mapping: DENY Listing: N/A
```

The /tmp share mapped and listed successfully with no credentials. This is a write-accessible share — in a real engagement this could be used for file staging, payload delivery, or data exfiltration.

---

## Why This Matters

Null sessions are a pre-authentication information leak. Before an attacker has cracked a single password or exploited a single service, they already have a full username list for the machine. That list directly feeds into every subsequent phase — brute force, targeted exploitation, post-exploitation privilege escalation planning.

In a real corporate environment, a Samba server exposing null sessions on a business network means every employee (and any attacker who reaches the network) can enumerate all user accounts silently.

---

## Fix

Disable null sessions in Samba configuration:

```ini
# /etc/samba/smb.conf
[global]
restrict anonymous = 2
```

`restrict anonymous = 2` prevents null session connections entirely. Restart Samba after the change:

```bash
systemctl restart smbd nmbd
```

Additionally, firewall ports 139 and 445 to allow connections only from known management hosts and trusted network segments. SMB should never be exposed to the internet or untrusted internal segments.

---

_@kayShahbaaz (kayn0x)_