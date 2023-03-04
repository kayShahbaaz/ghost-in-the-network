# Writeup 01 — Host Discovery
**Project: Ghost in the Network**

---

## Objective

The first step on any internal network assessment is figuring out what's actually alive on the subnet. Before scanning ports or researching vulnerabilities, you need to know which hosts are up. This phase covers the host discovery process using Netdiscover and an Nmap ping sweep.

---

## Why ARP-Based Discovery First

On a local network segment, ARP (Address Resolution Protocol) is the most reliable discovery method. Unlike ICMP ping sweeps, ARP works at Layer 2 — it doesn't care about firewall rules, host-based firewalls, or ICMP filtering. Any host that's connected to the network will respond to ARP requests because it has to — that's how the network functions.

Netdiscover passively listens for ARP traffic and actively sends ARP requests to map the subnet. It's quieter than a full Nmap scan and gets results faster on a local segment.

---

## Netdiscover — ARP Sweep

```bash
netdiscover -r 192.168.56.0/24 -i eth0
```

**Flags:**
- `-r 192.168.56.0/24` — scan this subnet range
- `-i eth0` — use this network interface

**Results:**

```
IP At MAC Address Count Len MAC Vendor
192.168.56.1 0a::00:00 1 42 VirtualBox
192.168.56.100 :ab:cd:ef 1 42 VirtualBox (DHCP)
192.168.56.101 : 1 42 VirtualBox ← TARGET
```

Three hosts responded. The `` MAC prefix is the VirtualBox OUI (Organisationally Unique Identifier) — confirms all hosts are VMs on the same hypervisor as expected. Target confirmed at **192.168.56.101**.

---

## Nmap Ping Sweep — Cross-Verification

After Netdiscover, a quick Nmap ping sweep was run to cross-verify and get hostnames:

```bash
nmap -sn 192.168.56.0/24
```

`-sn` means "no port scan" — just host discovery using ICMP echo, TCP SYN to port 443, TCP ACK to port 80, and ICMP timestamp requests. Confirmed the same three hosts.

---

## What This Phase Established

- **Target IP confirmed: 192.168.56.101**
- One target on the subnet — focused engagement
- MAC vendor confirms VirtualBox VM — consistent with lab setup
- No additional unexpected hosts — clean lab environment

With the target confirmed, the next phase was a full port scan to map the complete attack surface.

---

_@kayShahbaaz (kayn0x)_
