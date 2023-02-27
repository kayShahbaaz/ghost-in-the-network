# Lab Environment Setup Guide
### Metasploitable2 on VirtualBox — Isolated Local Lab |

---

## Overview

This guide documents the lab setup used for the Project network penetration test. The environment consists of two VMs on a VirtualBox host-only network — Kali Linux as the attacker machine and Metasploitable2 as the target. Everything is completely isolated from the internet and home network.

**Total setup time:** approximately 45 minutes
**Cost:** Free — all software is open source

---

## What You Need

| Software | Download |
|----------|---------|
| VirtualBox 7.0 | virtualbox.org |
| Kali Linux VirtualBox OVA | kali.org/get-kali |
| Metasploitable2 VM | sourceforge.net/projects/metasploitable |

**Hardware minimum:**
- 8GB RAM (4GB Kali + 1GB Metasploitable2 + 3GB host)
- 30GB free disk space
- CPU with virtualisation support (Intel VT-x or AMD-V enabled in BIOS)

---

## Step 1 — Download Metasploitable2

1. Go to: `https://sourceforge.net/projects/metasploitable/files/Metasploitable2/`
2. Download `metasploitable-linux-2.0.0.zip` (~800MB)
3. Extract the zip — you will get a folder containing `.vmdk` and `.vmx` files

---

## Step 2 — Import Metasploitable2 into VirtualBox

Metasploitable2 comes as a VMware `.vmx` file. VirtualBox can import it:

1. Open VirtualBox
2. Click **New**
3. Name: `Metasploitable2` | Type: `Linux` | Version: `Ubuntu (64-bit)`
4. RAM: `1024 MB`
5. For the hard disk: select **Use an existing virtual hard disk file**
6. Browse to and select the extracted `Metasploitable.vmdk` file
7. Click **Create**

---

## Step 3 — Set Kali Linux

1. Download Kali Linux VirtualBox OVA from kali.org/get-kali
2. VirtualBox → **File → Import Appliance**
3. Select the `.ova` file → Import
4. Increase RAM to 4096MB if possible
5. Default credentials: `kali` / `kali`

---

## Step 4 — Configure Host-Only Network

Both VMs must be on the same isolated host-only network.

**Set up the host-only adapter (if not done already):**
1. VirtualBox → **File → Host Network Manager**
2. Click **Create** if `vboxnet0` doesn't exist
3. Set IPv4 Address: `192.168.56.1`
4. Subnet Mask: `255.255.255.0`
5. Enable DHCP Server:
 - Server Address: `192.168.56.100`
 - Lower bound: `192.168.56.101`
 - Upper bound: `192.168.56.254`

**Set network adapter on Metasploitable2:**
1. Select Metasploitable2 VM → **Settings → Network**
2. Adapter 1 → **Host-Only Adapter** → `vboxnet0`

**Set network adapter on Kali:**
1. Select Kali VM → **Settings → Network**
2. Adapter 1 → **Host-Only Adapter** → `vboxnet0`

---

## Step 5 — Boot Both VMs

**Boot Metasploitable2:**
1. Start the VM
2. Login: `msfadmin` / `msfadmin`
3. Check IP: `ifconfig eth0`
4. Should show `192.168.56.101`

**Boot Kali Linux:**
1. Start the VM
2. Login: `kali` / `kali`
3. Check IP: `ip addr show eth0`
4. Should show `192.168.56.102` (or similar)

---

## Step 6 — Verify Connectivity

From Kali terminal:

```bash
# Ping the target
ping -c 3 192.168.56.101

# Should see replies:
# 64 bytes from 192.168.56.101: icmp_seq=1 ttl=64 time=0.44 ms
```

If ping succeeds, the lab is ready.

---

## Step 7 — Take Snapshots

Before any testing, snapshot both VMs:

- VirtualBox → select VM → **Machine → Take Snapshot**
- Name: `Clean baseline — pre-testing`

Metasploitable2 can be reset to this snapshot at any time if it gets corrupted during testing.

---

## Network Architecture

```

 Windows 10 Host 
 
   
  Kali Linux   Metasploitable2  
  192.168.56.102  192.168.56.101  
  (Attacker)   Ubuntu 8.04  
    vsftpd 2.3.4  
   
  
 vboxnet0 Host-Only 
 192.168.56.0/24 
 NO INTERNET ACCESS 

```

---

## Metasploitable2 Default Credentials

| Service | Username | Password |
|---------|---------|---------|
| System login | msfadmin | msfadmin |
| MySQL | root | (empty) |
| PostgreSQL | postgres | postgres |
| Tomcat | tomcat | tomcat |

These credentials are intentionally weak — Metasploitable2 is designed to be compromised.

---

## Troubleshooting

**Metasploitable2 gets a different IP:**
```bash
# On Metasploitable2, set static IP
sudo nano /etc/network/interfaces
# Change dhcp to static:
# iface eth0 inet static
# address 192.168.56.101
# netmask 255.255.255.0
# gateway 192.168.56.1
sudo /etc/init.d/networking restart
```

**Can't reach target from Kali:**
```bash
# Verify both VMs use Host-Only adapter
# Verify host-only network is configured correctly
# Try: sudo arp-scan --interface=eth0 192.168.56.0/24
```

**VirtualBox won't start VMs (virtualisation error):**
- Enable VT-x/AMD-V in BIOS
- On Windows: `bcdedit /set hypervisorlaunchtype off` (run as Administrator, reboot)

---

_@kayShahbaaz (kayn0x)_
