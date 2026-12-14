# Nmap: The Basics

TryHackMe, Cyber Security 101 > Networking | Completed 2026-11-18

## Situation

I'm on a network and need to know which devices are alive and which services are running on them. Doing that by hand (ping, arp-scan, telnetting to ports one by one) is slow and has gaps. Ping gets nothing if ICMP is blocked, and arp-scan only works on my own local network. Nmap, an open-source scanner first released in 1997, handles both jobs.

## Task

Learn the basics of Nmap: discover live hosts, find open ports, tell the scan types apart, detect service and OS versions, control scan speed, and save the results.

## Action

### Task 1: Introduction

- A /24 has 256 addresses but only 254 usable, since two are reserved. There are 65,535 TCP ports and the same number of UDP ports.

### Task 2: Host Discovery

- Target formats: range (192.168.0.1-10), subnet (192.168.0.1/24), or hostname.
- `-sn` (ping scan) finds live hosts without port scanning. It's quieter but tells you nothing about services.
- Local network: Nmap sends ARP requests. A reply means the host is up, and I also get MAC addresses, so I can guess the vendor.
- Remote network: no ARP is possible. Nmap sends an ICMP echo request, an ICMP timestamp request, a TCP SYN to port 443 and a TCP ACK to port 80. A silent host looks down.
- `-PS`, `-PA` and `-PU` give finer control (outside this room).
- `-sL` (list scan) lists targets without scanning, to confirm the list first.
- A normal user is limited to basic scans, so I ran Nmap with sudo.

### Task 3: Port Scanning

- A network service is any process listening on a TCP or UDP port.
- `-sT` (connect scan) completes the three-way handshake, then tears it down with RST-ACK.
- `-sS` (SYN scan) sends only the SYN. An open port replies SYN-ACK and Nmap answers RST, so there are fewer logs.
- `-sU` (UDP scan) covers DNS, DHCP, NTP, SNMP and VoIP. Closed UDP ports return ICMP port unreachable.
- Default is the 1,000 most common ports. `-F` scans 100, `-p10-1024` a range, `-p-` all 65,535.

### Task 4: Version Detection

- `-O` does OS detection. It's an educated guess, not exact.
- `-sV` does service/version detection. It sends extra probes, so it's slower.
- `-A` combines OS detection, version detection, traceroute and more.
- `-Pn` treats every host as online, for hosts that don't answer ping.

### Task 5: Timing

- Templates T0-T5: paranoid, sneaky, polite, normal, aggressive, insane (`-T4` or `-T aggressive`).
- Slower scans are less likely to trip an IDS. A 100-port scan took about 9.8 hours at T0, 27.5 minutes at T1, 40.6 seconds at T2, 0.15 seconds at T3 and 0.13 at T4.
- `--min-parallelism` / `--max-parallelism` set simultaneous probes. `--min-rate` / `--max-rate` set packets per second for the whole scan. `--host-timeout` is the longest wait on a slow host.

### Task 6: Output

- `-v` adds real-time progress, and `-d` gives debugging output (up to `-d9`).
- Saving: `-oN` (normal), `-oX` (XML), `-oG` (grepable), `-oA <basename>` (all three).

### Task 7: Conclusion

- With sudo the default scan is `-sS`. As a normal user it falls back to `-sT`, because crafting a bare SYN needs root.

## Result

I can discover hosts, scan TCP and UDP ports, fingerprint services and OS, tune speed and save output. The room's debrief noted that I ran some scans without a target and switched scan types without a clear goal early on. Next time I'll confirm the target with `-sL`, check it's reachable with `-sn`, and only then pick one deliberate scan type.

## Key terms

- **Ping scan (`-sn`) / list scan (`-sL`):** discovery only / list targets only
- **Connect (`-sT`) / SYN (`-sS`) / UDP (`-sU`):** scan types
- **Well-known ports:** 1-1023
- **Timing templates:** T0-T5
