# Analyze Your First Packet with Wireshark

Practice activity from the Google Cybersecurity Certificate, 2026-11-17

## Situation

I was acting as a security analyst investigating traffic to a website. I was given a packet capture file (sample.pcap) of a user connecting to an internet site, opened in Wireshark on a Windows VM.

## Task

- Identify the source and destination IP addresses in the web browsing session
- Examine which protocols were used when the user connected to the site
- Inspect individual packets to see what information the systems sent and received

## Action

### Task 1: Explore the data

- Opened sample.pcap and learned the packet list columns: No., Time, Source, Destination, Protocol, Length and Info.
- Noticed the coloring rules: light blue was DNS, green was TCP/HTTP, light pink was ICMP.

### Task 2: Basic filter and packet inspection

- Applied an `ip.addr` filter, which matches packets where the address is either source or destination.
- Opened a TCP packet and expanded each layer: Frame, Ethernet II (MAC addresses), IPv4 (IPs and the protocol carried) and TCP (ports, sequence numbers, flags).

### Task 3: Filter by source, destination and MAC

- `ip.src` showed only packets sent from an address, and `ip.dst` only packets sent to it.
- `eth.addr` showed traffic to or from one MAC address, regardless of protocol.
- Found the Time to Live and Protocol fields in the IPv4 subtree.

### Task 4: DNS traffic

- Applied `udp.port == 53`. The query was looking up opensource.google.com.
- Expanded Answers in the response to see the IP addresses it resolved to.

### Task 5: TCP traffic and payload search

- Applied `tcp.port == 80` to see the web traffic. The first packet's destination IP was 169.254.169.254.
- Filtered the TCP payload for "curl" to find the web requests made with the curl command.

## Result

I learned how to open a capture file, drill into a packet layer by layer, and use display filters to cut a noisy capture down to the traffic that matters.

## Key terms

- **Packet capture (pcap):** a saved recording of network traffic
- **Display filter:** limits which packets are shown without deleting any
- **`ip.addr` / `ip.src` / `ip.dst` / `eth.addr`:** IP (either direction, source, destination) and MAC filters
- **TTL:** an IP header field that limits how long a packet can keep traveling
- **Ports:** UDP 53 (DNS), TCP 80 (HTTP)
