# Nmap Evasion Techniques and Cheat Sheet

> **⚠️ Legal Disclaimer:** These techniques are for **authorized security assessments only**. Always obtain explicit written permission before scanning any systems you do not own. Unauthorized scanning may violate local laws and terms of service.

---

<p align="center">
  <img src="https://img.shields.io/badge/Nmap-7.94+-blue?logo=nmap&logoColor=white" alt="Nmap">
  <img src="https://img.shields.io/badge/Category-Red%20Team-red" alt="Category">
  <img src="https://img.shields.io/badge/Category-OPSEC-orange" alt="OPSEC">
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Advanced-green" alt="Level">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

---

## 📑 Table of Contents

- [Part 1: OPSEC Fundamentals](#part-1-opsec-fundamentals)
  - [1. What is OPSEC?](#1-what-is-opsec-operational-security)
  - [2. Why Not Scan Everything?](#2-why-not-scan-everything)
  - [3. OSINT Before Nmap](#3-use-osint-before-nmap)
  - [4. Timing Templates](#4-timing-options)
  - [5. Scan Delay](#5---scan-delay)
  - [6. Skip DNS (-n)](#6-why-use--n)
  - [7. Skip Ping (-Pn)](#7-why-use--pn)
  - [8. IP vs Domain](#8-why-use-ip-instead-of-domain)
  - [9. Data Padding](#9-data-padding---data-length)
  - [10. TTL Spoofing](#10-ttl---ttl)
  - [11. User-Agent Spoofing](#11-user-agent-spoofing)
  - [12. ProxyChains](#12-proxychains)
  - [13. SSH SOCKS Proxy](#13-ssh-socks-proxy)
  - [14. Residential Proxies](#14-residential-proxy)
  - [15. Multiple Proxies](#15-why-multiple-proxies)
  - [16. TCP Connect Scan (-sT)](#16-why-tcp-connect-scan--st)
  - [17. Final Scan Command](#17-final-scan-command)
- [Part 2: Advanced Evasion](#part-2-advanced-evasion)
  - [18. Decoy Scanning (-D)](#18-decoy-scanning--d)
  - [19. Packet Fragmentation (-f, --mtu)](#19-packet-fragmentation--f---mtu)
  - [20. Source Port Spoofing](#20-source-port-spoofing---source-port)
  - [21. Idle / Zombie Scan (-sI)](#21-idle--zombie-scan--si)
  - [22. Host & Port Randomization](#22-host--port-randomization)
- [Part 3: Detection & Limitations](#part-3-detection--limitations)
- [Quick Reference Cheat Sheet](#-quick-reference-cheat-sheet)

---

# Part 1: OPSEC Fundamentals

## 1. What is OPSEC (Operational Security)?

OPSEC means:

> **Protecting yourself so the target cannot easily identify you or detect your activities.**

### Normal Beginner Approach

```bash
nmap -A target.com
```

This sends a lot of packets quickly. IDS/IPS detects it immediately.

### Red Team Approach

A red team tries to make the traffic look like normal network traffic.

```
Normal User:
Laptop
   |
Target

Red Team:
Laptop
   |
Proxy 1
   |
Proxy 2
   |
Target
```

The target never sees your real IP.

---

## 2. Why Not Scan Everything?

Most beginners do:

```bash
nmap -p- target
```

This scans **65,535 ports** — extremely noisy.

Imagine someone checking every single door of your house. That looks suspicious.

### Targeted Port Scanning

Instead, a red team asks: **Which ports actually matter?**

| Target Type | Key Ports |
|-------------|-----------|
| **Windows** | 445, 3389 |
| **Web Server** | 80, 443, 8080 |
| **Database** | 3306, 1433, 5432 |
| **Mail** | 25, 587, 993, 995 |
| **DNS** | 53 |
| **SSH** | 22 |

Scan only those. Less traffic. Less detection.

---

## 3. Use OSINT Before Nmap

Instead of scanning first, look for public information.

### OSINT Sources

| Source | What It Reveals |
|--------|----------------|
| **Shodan** | Open ports, services, banners, technologies |
| **Censys** | Certificates, host information, open ports |
| **SecurityTrails** | DNS records, subdomains, historical data |
| **Old DNS Records** | Previous IP addresses, infrastructure changes |
| **SSL Certificates** | Domain names, certificate transparency logs |

Sometimes Shodan already tells you:

```
Open Ports: 80, 443, 8080
Apache Version: 2.4.41
Nginx Version: 1.18.0
```

**No scan needed.** No packets reach the target. No alarms.

---

## 4. Timing Options

Nmap timing templates control scan speed and stealth.

| Template | Speed | Use Case |
|----------|-------|----------|
| **`-T0` (Paranoid)** | Extremely slow | Maximum stealth, can take hours |
| **`-T1` (Sneaky)** | Very slow | High stealth, minimal detection |
| **`-T2` (Polite)** | Slow | Waits more between packets |
| **`-T3` (Normal)** | Default | Balanced speed and stealth |
| **`-T4` (Aggressive)** | Fast | Quick scans, more detectable |
| **`-T5` (Insane)** | Very fast | Extremely noisy, easy to detect |

### Examples

```bash
# Paranoid - 100 ports may take 8+ hours
nmap -T0 target.com

# Polite - waits between packets
nmap -T2 target.com

# Sneaky - very slow but stealthy
nmap -T1 -p 22,80,443 target.com
```

**Key Insight:** IDS often ignores traffic that is slow enough (`-T0`, `-T1`) because it doesn't create burst patterns.

---

## 5. --scan-delay

Instead of timing templates, you can choose the exact delay between probes.

```bash
nmap --scan-delay 30s target.com
```

**What happens:**
```
Scan Port 80 → wait 30 sec → Scan Port 443 → wait 30 sec → Scan Port 22
```

Very stealthy. No burst traffic. IDS sees sporadic, random-looking connections.

---

## 6. Why use -n?

Normally, Nmap performs DNS resolution:

```
Target Domain → DNS Query → IP Address
```

DNS requests create extra traffic. Logs can reveal **who looked up this domain**.

```bash
nmap -n target.com
```

**Result:** No DNS lookup. Only IP communication. Less noise.

---

## 7. Why use -Pn?

Normally, Nmap first sends ICMP ping:

```
ICMP Ping → "Are you alive?"
```

**Problems:**
- ICMP is easy to detect
- ProxyChains cannot proxy ICMP
- Firewalls often block ICMP

```bash
nmap -Pn target.com
```

**Result:** Skip host discovery. Treat target as alive. Immediately scan. No ICMP noise.

---

## 8. Why use IP instead of domain?

```bash
# Instead of this:
nmap example.com

# Use this:
nmap 192.168.x.x
```

**Reason:** No DNS resolution. No extra packets. Less noise.

---

## 9. Data Padding (--data-length)

```bash
nmap --data-length 24 target.com
```

Nmap adds **24 random bytes** inside packets.

**Why?** IDS signatures often expect normal Nmap packet sizes.

| Without | With `--data-length 24` |
|---------|------------------------|
| 40 Bytes | 64 Bytes |

Signature matching becomes harder because packet size doesn't match expected patterns.

---

## 10. TTL (--ttl)

TTL (Time To Live) — every operating system has a default TTL.

| OS | Default TTL |
|----|-------------|
| **Windows** | 128 |
| **Linux** | 64 |
| **Mac** | 64 |

```bash
# Pretending to be Windows
nmap --ttl 128 target.com

# Pretending to be Linux
nmap --ttl 64 target.com
```

This helps blend with the environment. If the target network is mostly Windows, use TTL 128.

---

## 11. User-Agent Spoofing

When using `-sV`, Nmap performs version detection. Sometimes HTTP requests include:

```
User-Agent: Nmap Scripting Engine
```

That is suspicious.

**Instead, use normal browser User-Agent:**

```bash
# Example with http-useragent script
nmap --script http-useragent --script-args http.useragent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" target.com
```

Looks like normal browser traffic.

---

## 12. ProxyChains

```
Without ProxyChains:
You → Target (Target logs YOUR IP)

With ProxyChains:
You → Proxy → Target (Target sees PROXY IP)
```

**Configuration:** `/etc/proxychains.conf`

```bash
# Add proxy to config
# socks5 127.0.0.1 1080

# Run Nmap through ProxyChains
proxychains nmap -sT -n -Pn target.com
```

**Note:** ProxyChains only works with **TCP Connect scans (`-sT`)**, not SYN scans (`-sS`).

---

## 13. SSH SOCKS Proxy

SSH can create a SOCKS proxy.

```bash
ssh -D 1080 user@server
```

**Creates:** SOCKS Proxy at `127.0.0.1:1080`

Now every application supporting SOCKS can use it.

```
Laptop → SSH Tunnel → VPS → Target
```

**Configure ProxyChains:**
```
socks5 127.0.0.1 1080
```

---

## 14. Residential Proxy

Cloud servers (AWS, Azure, DigitalOcean) are commonly blocked because attackers often use them.

**Residential proxies** route traffic through residential internet connections, appearing like ordinary consumer traffic.

```
Laptop → VPS → Residential Proxy → Target
```

Target thinks: *"A home internet user scanned me."* Not *"AWS Server."*

---

## 15. Why Multiple Proxies?

**Without proxies:**
```
Target → Your IP (Investigation finished)
```

**With multiple proxies:**
```
Target → Residential Proxy → VPS → You
```

An investigator would first see the residential proxy. Without access to intermediary logs, tracing further becomes significantly more difficult.

---

## 16. Why TCP Connect Scan (-sT)?

ProxyChains works only with **full TCP connections**. It cannot proxy raw SYN packets.

```bash
# Use this (works with ProxyChains)
nmap -sT target.com

# NOT this (does NOT work with ProxyChains)
nmap -sS target.com
```

| Scan Type | ProxyChains Compatible | Why |
|-----------|----------------------|-----|
| `-sT` (TCP Connect) | ✅ Yes | Full TCP handshake |
| `-sS` (SYN Stealth) | ❌ No | Raw SYN packets |

---

## 17. Final Scan Command

The recommended stealth scan command with ProxyChains:

```bash
proxychains nmap -sT -n -Pn -p 445,8080 <target-ip>
```

| Flag | Purpose |
|------|---------|
| `proxychains` | Route traffic through configured proxies |
| `-sT` | TCP Connect scan (works through proxies) |
| `-n` | Skip DNS resolution |
| `-Pn` | Skip host discovery (no ICMP ping) |
| `-p 445,8080` | Scan only specific ports |
| `<target-ip>` | Use IP directly (no DNS) |

This combination reduces unnecessary network traffic and is compatible with ProxyChains.

---

# Part 2: Advanced Evasion

## 18. Decoy Scanning (-D)

### What is Decoy Scanning?

Decoy scanning hides your real IP among multiple fake (decoy) IP addresses. The target sees connections from multiple IPs simultaneously, making it extremely difficult to identify the real attacker.

```
Normal Scan:
[Your IP] ──────► [Target]

Decoy Scan:
[Decoy 1] ──────┐
[Decoy 2] ──────┤
[Decoy 3] ──────┼──► [Target]
[Your IP] ──────┤     (Can't tell which is real)
[Decoy 4] ──────┘
```

### Syntax & Examples

```bash
# Basic decoy scan with 5 random decoy IPs
nmap -D RND:5 target.com

# Use specific decoy IPs (must be online/valid)
nmap -D 192.168.1.50,192.168.1.51,ME target.com

# Mix of random and specific decoys
nmap -D RND:3,192.168.1.100,ME target.com

# Use ME to position your real IP (ME = your IP)
nmap -D RND:10,ME target.com

# Full stealth command with decoys
nmap -sS -T2 -D RND:5,ME -p 22,80,443 target.com
```

### ⚠️ Important Notes

| Consideration | Details |
|--------------|---------|
| **Decoy IPs must be online** | If decoys are offline, target may filter them out |
| **Don't use innocent third-party IPs** | Decoy traffic floods the decoy IPs with SYN packets |
| **ME positioning matters** | Place `ME` in different positions to vary your position in logs |
| **IDS can still detect** | Advanced IDS may correlate timing patterns to identify the real scanner |
| **Network load** | Generating decoy traffic increases network bandwidth usage |

---

## 19. Packet Fragmentation (-f, --mtu)

### What is Packet Fragmentation?

Packet fragmentation splits Nmap's probe packets into smaller IP fragments. Many IDS/IPS systems rely on signature matching against complete packets. By fragmenting packets, you can bypass simple signature-based detection.

```
Normal Packet:
┌─────────────────────────────┐
│ IP Header │ TCP Header │ Data │  ← IDS easily matches signature
└─────────────────────────────┘

Fragmented Packet (-f):
┌─────────────────┐ ┌─────────────────┐
│ IP Header │ Frag 1 │ │ IP Header │ Frag 2 │  ← Signature broken across fragments
└─────────────────┘ └─────────────────┘
```

### Syntax & Examples

```bash
# Fragment packets into 8-byte fragments (default with -f)
nmap -f target.com

# Fragment into 16-byte fragments
nmap -f -f target.com
# Or
nmap --mtu 16 target.com

# Custom MTU size (must be multiple of 8)
nmap --mtu 24 target.com
nmap --mtu 8 target.com   # Extremely small fragments

# Combine with other stealth options
nmap -sS -f -T2 -D RND:3 target.com

# Fragmentation with specific port scan
nmap -sS -f --mtu 16 -p 22,80,443,3306,8080 target.com
```

### MTU Size Reference

| MTU Value | Fragment Size | Use Case |
|-----------|--------------|----------|
| `8` | 8 bytes | Maximum evasion, very slow |
| `16` | 16 bytes | High evasion, slow |
| `24` | 24 bytes | Balanced evasion/speed |
| `32` | 32 bytes | Moderate evasion |
| Default (no flag) | ~1500 bytes | No fragmentation |

### ⚠️ Important Notes

- **Must be multiple of 8:** `--mtu` values must be multiples of 8 (e.g., 8, 16, 24, 32)
- **Modern IDS reassembles:** Advanced IDS/IPS (Suricata, Snort with frag3) can reassemble fragments
- **Performance impact:** Smaller fragments = more packets = slower scans
- **Network compatibility:** Some networks drop fragmented packets entirely
- **IPv6 limitation:** Fragmentation works differently in IPv6; less effective

---

## 20. Source Port Spoofing (--source-port)

### What is Source Port Spoofing?

Source port spoofing allows you to set a specific source port for your scan packets. Many firewalls and ACLs are configured to allow traffic from "trusted" ports like 53 (DNS), 20 (FTP data), or 80/443 (HTTP/HTTPS).

```
Normal Scan:
[Your IP:RandomPort] ──────► [Target:80]  ← Firewall may block random ports

Source Port 53:
[Your IP:53] ─────────────► [Target:80]  ← Firewall thinks it's DNS response!
```

### Common "Trusted" Source Ports

| Port | Protocol | Why It's Trusted |
|------|----------|-----------------|
| `20` | FTP-Data | Data transfer mode |
| `53` | DNS | DNS responses expected from port 53 |
| `67` | DHCP | DHCP responses |
| `80` | HTTP | Return web traffic |
| `443` | HTTPS | Return encrypted web traffic |
| `123` | NTP | Time synchronization |
| `161` | SNMP | Network management |

### Syntax & Examples

```bash
# Spoof source port 53 (DNS)
nmap --source-port 53 target.com
# Or shorthand:
nmap -g 53 target.com

# Spoof source port 80 (HTTP)
nmap --source-port 80 -sS target.com

# Spoof source port 20 (FTP data)
nmap --source-port 20 target.com

# Combine with decoy scanning
nmap -sS --source-port 53 -D RND:5 target.com

# Full command with source port and fragmentation
nmap -sS -f -g 53 -T2 -p 80,443 target.com
```

### When It Works

✅ **Effective against:**
- Simple stateless firewalls with port-based ACLs
- Misconfigured routers allowing "established" traffic from port 53
- Legacy firewall rules trusting DNS return traffic

❌ **Not effective against:**
- Stateful firewalls tracking full TCP handshakes
- Modern next-gen firewalls (NGFW) with application awareness
- IDS/IPS with behavioral analysis
- Firewalls using deep packet inspection (DPI)

### ⚠️ Important Notes

- **Requires root/admin privileges:** Changing source ports requires raw socket access
- **Return path issue:** If you spoof port 53, responses come to port 53 on your machine
- **Not true spoofing:** The source IP is still yours; only the port is changed
- **Some ISPs block:** Some ISPs filter traffic with unusual source ports

---

## 21. Idle / Zombie Scan (-sI)

### What is Idle (Zombie) Scan?

Idle scan is one of the most stealthy scanning techniques in Nmap. It allows you to scan a target **without ever sending a packet to the target from your real IP address**. Instead, you use an "idle" (zombie) host as a proxy/reflector.

```
Normal Scan:
[Your IP] ──────SYN──────► [Target]  ← Your IP is logged!

Idle Scan:
[Your IP] ──────► [Zombie Host] ──────► [Target]
                     ▲                      │
                     └──────SYN/ACK─────────┘

Your IP never appears in target's logs!
Target only sees Zombie Host's IP!
```

### How It Works (The IP ID Sequence)

Idle scan exploits predictable IP ID sequencing in the zombie host:

1. **Probe Zombie:** You check the zombie's current IP ID counter
2. **Spoof Scan:** You send a SYN packet to the target with the zombie's IP as the source
3. **Target Responds:** 
   - If port is **OPEN**: Target sends SYN/ACK to zombie
   - If port is **CLOSED**: Target sends RST to zombie
4. **Zombie Reacts:**
   - Receives SYN/ACK → Zombie sends RST (IP ID increments by 1)
   - Receives RST → Zombie ignores (IP ID stays same)
5. **Probe Zombie Again:** You check the zombie's IP ID again
   - IP ID increased by 2 → Port is **OPEN** on target
   - IP ID increased by 1 → Port is **CLOSED** on target

### Finding a Good Zombie Host

A good zombie host must have:
- **Predictable IP ID sequence** (incremental, not random)
- **Low traffic** (idle) - hence the name "idle scan"
- **Accessible to you** (you can send/receive packets to it)

```bash
# Find potential zombie hosts using Nmap's IP ID sequence test
nmap -O -v 192.168.1.0/24

# Look for hosts with "IP ID Sequence Generation: Incremental"
# Or use Nmap's script:
nmap --script ipidseq 192.168.1.0/24
```

### Syntax & Examples

```bash
# Basic idle scan using a zombie host
nmap -sI 192.168.1.50 target.com

# Idle scan with specific ports
nmap -sI 192.168.1.50 -p 22,80,443,3306 target.com

# Idle scan with timing template
nmap -sI 192.168.1.50 -T2 target.com

# Full stealth: Idle scan + fragmentation + decoy
nmap -sI 192.168.1.50 -f -T2 -p 80,443 target.com
```

### Zombie Host Requirements

| Requirement | Why It Matters |
|-------------|--------------|
| **Incremental IP ID** | Nmap must predict the IP ID sequence |
| **Idle/Low traffic** | Other traffic changes IP ID unpredictably |
| **No SYN cookies** | SYN cookies randomize responses |
| **Not behind firewall** | Must receive spoofed SYN packets |
| **Different network** | Ideally not on the same subnet as you |

### ⚠️ Important Notes

- **Most stealthy scan possible:** Your IP never touches the target's network
- **Hard to find good zombies:** Modern OS randomize IP IDs (Linux, Windows, macOS)
- **Printers/IoT devices:** Often make good zombies (poor IP ID randomization)
- **Legal implications:** You are using someone else's system without permission
- **Requires root:** Raw socket access needed for spoofing
- **Asymmetric routing:** If zombie and target are on different paths, scan may fail

---

## 22. Host & Port Randomization

### What is Randomization?

Randomization techniques prevent your scan from following predictable patterns. Instead of scanning ports sequentially (1, 2, 3, 4...) or hosts in order, Nmap randomizes the order, making it harder for IDS to detect scanning patterns.

```
Sequential Scan (Easy to detect):
Port 1 → Port 2 → Port 3 → Port 4 → Port 5... (Pattern!)

Randomized Scan (Harder to detect):
Port 443 → Port 22 → Port 8080 → Port 80 → Port 3306... (No pattern!)
```

### Host Randomization (--randomize-hosts)

When scanning multiple targets, randomize the order in which hosts are scanned.

```bash
# Randomize host scanning order
nmap --randomize-hosts 192.168.1.1-254

# Combine with timing and decoys
nmap -sS -T2 --randomize-hosts -D RND:3 192.168.1.1-254

# With input file
nmap -iL targets.txt --randomize-hosts -T2
```

### Port Randomization (-r)

> **Note:** Nmap randomizes port order **by default**. The `-r` flag disables this and forces sequential (1, 2, 3...) port scanning instead.

```bash
# Default: Ports are randomized (good for stealth)
nmap -p 1-1000 target.com

# Force sequential (less stealthy, but predictable)
nmap -r -p 1-1000 target.com

# Port order is randomized by default - this is good!
# You can verify with: nmap -p 1-10 --packet-trace target.com
```

### Why Randomization Matters

| Technique | Benefit |
|-----------|---------|
| **Host Randomization** | Prevents sequential subnet scanning patterns |
| **Port Randomization** | Avoids "port sweep" signatures in IDS |
| **Combined** | Makes traffic look like random background noise |

### Advanced Randomization Techniques

```bash
# Randomize both hosts and timing
nmap -sS -T2 --randomize-hosts --scan-delay 5s -iL targets.txt

# Randomize with decoys and fragmentation
nmap -sS -f -T2 --randomize-hosts -D RND:5 -p 22,80,443,8080 targets.txt

# Randomize with source port spoofing
nmap -sS -g 53 --randomize-hosts -T2 -p 80,443 192.168.1.0/24
```

### ⚠️ Important Notes

- **Port randomization is default:** Nmap automatically randomizes port order unless `-r` is used
- **Host randomization is NOT default:** Must use `--randomize-hosts` explicitly
- **Seed consistency:** Use `--randomize-hosts` with the same seed for reproducible scans
- **Performance impact:** Minimal - randomization adds negligible overhead
- **IDS correlation:** Advanced IDS may still correlate by timing or source IP

---


# Part 3: Detection & Limitations

## What Can Still Detect These Techniques?

| Defense | Detection Capability |
|---------|---------------------|
| **Modern IDS/IPS** | Suricata, Snort with frag3 can reassemble fragments |
| **Behavioral Analysis** | Correlates timing patterns across decoys |
| **NetFlow/sFlow** | Analyzes traffic patterns at the network level |
| **Honeypots** | Detects scanning regardless of source obfuscation |
| **Rate Limiting** | Slows down or blocks all suspicious traffic |
| **ML-Based Detection** | Learns normal patterns and flags deviations |
| **TLS/JA3 Fingerprinting** | Identifies Nmap by TLS handshake characteristics |

## Limitations of Each Technique

| Technique | Limitation |
|-----------|------------|
| **Decoy Scanning** | Decoy IPs must be online; advanced IDS correlates timing |
| **Fragmentation** | Modern IDS reassembles; some networks drop fragments |
| **Source Port Spoofing** | Only bypasses simple ACLs; NGFWs see through it |
| **Idle Scan** | Hard to find good zombies; modern OS randomize IP IDs |
| **Randomization** | Doesn't hide the source IP; only breaks sequential patterns |
| **ProxyChains** | Only works with TCP Connect scans (`-sT`) |

## Best Practices

1. **Combine techniques:** Never rely on a single evasion method
2. **Perform OSINT first:** Use Shodan, Censys to reduce scan scope
3. **Scan only necessary ports:** `-p-` is extremely noisy
4. **Use proxies:** Route through SOCKS/HTTP proxies when possible
5. **Monitor your own traffic:** Use Wireshark to verify what you're sending
6. **Assume detection:** No technique is 100% invisible
7. **Document everything:** Log your scan parameters for reproducibility
8. **Use residential proxies** for cloud-targeted assessments
9. **Always obtain written authorization** before testing

---

# 🔥 Quick Reference Cheat Sheet

## Basic OPSEC

```bash
# Skip DNS, skip ping, slow timing, specific ports
nmap -n -Pn -T2 -p 22,80,443 192.168.1.1

# With scan delay
nmap -n -Pn --scan-delay 10s -p 80,443 target.com

# With data padding and TTL spoofing
nmap -n -Pn --data-length 24 --ttl 64 -T2 target.com

# ProxyChains compatible scan
proxychains nmap -sT -n -Pn -p 445,8080 <target-ip>
```

## Advanced Evasion

```bash
# Decoy Scanning
nmap -D RND:5 target.com              # 5 random decoys
nmap -D 192.168.1.50,ME target.com    # Specific decoy + your IP

# Packet Fragmentation
nmap -f target.com                    # 8-byte fragments
nmap --mtu 16 target.com              # 16-byte fragments
nmap -f -f target.com                 # 16-byte fragments (double -f)

# Source Port Spoofing
nmap --source-port 53 target.com      # Spoof port 53
nmap -g 53 target.com                 # Short form

# Idle / Zombie Scan
nmap -sI 192.168.1.50 target.com      # Use zombie host
nmap --script ipidseq 192.168.1.0/24  # Find zombie candidates

# Randomization
nmap --randomize-hosts 192.168.1.0/24 # Randomize host order
# (Port randomization is DEFAULT - no flag needed)
```

## Ultimate Combo Commands

```bash
# Maximum Stealth (Single Target) - with Zombie
sudo nmap -sI 192.168.1.50 -f -g 53 -D RND:5,ME -T1 --scan-delay 30s -p 22,80,443,8080,3306 target.com

# Stealth Network Scan (No Zombie)
sudo nmap -sS -f --mtu 16 -g 53 -D RND:10,ME -T2 --randomize-hosts --scan-delay 10s -p 22,80,443,445,3389,8080 192.168.1.0/24

# Quick Stealth (Time-Constrained)
sudo nmap -sS -f -D RND:3,ME -T3 --randomize-hosts -p 22,80,443 target.com

# ProxyChains Stealth
proxychains nmap -sT -n -Pn -f -g 53 --scan-delay 15s -p 80,443,8080 target.com
```


## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

> **Remember:** With great power comes great responsibility. Use these techniques ethically and legally.

---

<p align="center">
  <sub>Built with ❤️ for the cybersecurity community</sub>
</p>

## Related projects

| Project | What it does |
| --- | --- |
| [network-vapt-checklist](https://github.com/akhileshbarad017/network-vapt-checklist) | Network penetration testing checklist |
| [api-vapt-checklist](https://github.com/akhileshbarad017/api-vapt-checklist) | API penetration testing checklist |
| [nessus-report-automation](https://github.com/akhileshbarad017/nessus-report-automation) | Nessus PDF to Excel converter |
| [nessus-html-report-automation](https://github.com/akhileshbarad017/nessus-html-report-automation) | Nessus HTML to Excel converter |
