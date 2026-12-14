# Tcpdump: The Basics

TryHackMe, Cyber Security 101 > Networking | Easy | Completed 2026-11-17

## Situation

Tcpdump is a command-line packet capture tool. It's often the only capture tool on servers, routers and firewalls that have no GUI. The room covers how to capture packets, save them, filter them, and control how they're displayed. It builds on the earlier Networking rooms.

## Task

Learn the core tcpdump options and the pcap-filter syntax well enough to work through a capture file and find specific traffic.

## Action

### Task 1: Introduction

- Tcpdump and its libpcap library are written in C/C++ and date from the late 1980s/early 1990s on Unix-like systems. That's why they're stable and fast.
- libpcap is the base for many other networking tools. It was ported to Windows as WinPcap.
- Started the lab machine and connected from the AttackBox over SSH.

### Task 2: Basic Packet Capture

- Running tcpdump with no arguments only proves it's installed. Real use needs an interface, a destination, and a display format.
- `-i INTERFACE` picks the interface, and `-i any` listens on all of them. `ip a s` lists the interfaces. The VM had a loopback and one network card (ens5).
- `-w FILE` saves packets to a .pcap file that Wireshark can open later. Nothing scrolls on screen when you use it.
- `-r FILE` reads packets back from a file, useful for studying protocols or analysing a capture of an attack.
- `-c COUNT` stops after a set number of packets. Without it, capture runs until Ctrl+C.
- `-n` stops DNS lookups on IP addresses. `-nn` also stops port-name resolution (80 shown as http).
- `-v` adds detail such as TTL, identification and total length. `-vv` and `-vvv` add more.
- Capturing live packets needs root or sudo.
- Example I ran: `sudo tcpdump -i ens5 -c 5 -n`

### Task 3: Filtering Expressions

- A network card sees far too much traffic to read all at once, so filter.
- By host: `host IP` or `host HOSTNAME`. Example: `sudo tcpdump host example.com -w http.pcap`
- By direction: `src host` and `dst host`.
- By port: `port 53` for DNS (UDP and TCP). `src port` and `dst port` narrow it to one side.
- By protocol: ip, ip6, udp, tcp, icmp, arp. icmp shows ping echo request/reply and traceroute time-exceeded. arp shows who is asking for whose MAC address.
- Logical operators: `and` (both true), `or` (either true), `not` (condition is not true).

### Task 4: Advanced Filtering

- `greater LENGTH` and `less LENGTH` match packets by size.
- `man pcap-filter` is the manual for the filter syntax.
- Binary operations: AND returns 1 only if both bits are 1, OR returns 1 unless both are 0, NOT flips the bit.
- Header byte filter format: `proto[expr:size]`. proto is the protocol, expr is the byte offset (0 is the first byte), size is 1, 2 or 4 bytes and optional.
- Examples from the manual: `ether[0] & 1 != 0` and `ip[0] & 0xf != 5`.
- TCP flags use `tcp[tcpflags]` with tcp-syn, tcp-ack, tcp-fin, tcp-rst and tcp-push.
  - `tcp[tcpflags] == tcp-syn` matches packets with ONLY SYN set
  - `tcp[tcpflags] & tcp-syn != 0` matches packets with at least SYN set
  - `tcp[tcpflags] & (tcp-syn|tcp-ack) != 0` matches SYN or ACK
- Filters with brackets or symbols need quotes so the shell doesn't misread them.

### Task 5: Displaying Packets

- `-q`: brief output
- `-e`: adds the link-level header, including MAC addresses
- `-A`: shows data as ASCII, only helpful for plain text
- `-xx`: shows data in hex, which works for any content
- `-X`: shows hex and ASCII together
- Hex is needed because ASCII fails on encrypted or compressed data and non-English alphabets.

## Result

I can capture on an interface, save to a pcap, read it back, and filter by host, port, protocol, size and TCP flags. Main takeaway: `==` matches a flag and nothing else, while `& ... != 0` matches "at least this flag". That matters for spotting things like SYN scans. The usual workflow is capture with `-w` on the remote box, copy the file over, and open it in Wireshark.

## Key terms

tcpdump, libpcap, pcap file, `-i -w -r -c`, `-n -nn`, `-q -e -A -xx -X`, BPF / pcap-filter, `proto[expr:size]`, `tcp[tcpflags]`
