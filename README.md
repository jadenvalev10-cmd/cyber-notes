# cyber-notes

Hi, I'm Jaden. I'm a computer science student working toward a job in cybersecurity.

These are my notes from TryHackMe rooms and the Google Cybersecurity Certificate, which I finished in December 2026. CompTIA Security+ is next. I keep them so I can come back and review, so some are detailed and some are short.

The companies and incidents in the certificate activities are practice scenarios, not real jobs.

## Start here

If you only read a few:

- [Phishing Triage Helper](projects/phishing-triage-helper.md): an app I made with AI that sorts suspicious emails, and the bugs testing turned up
- [Algorithm for File Updates in Python](google-cyber-cert/algorithm-for-file-updates-python.md): a script that removes IP addresses from an allow list
- [Phishing Playbook](google-cyber-cert/phishing-playbook-alert-ticket.md): evaluating an alert ticket and escalating it
- [Examine Alerts, Logs, and Rules with Suricata](google-cyber-cert/suricata-alerts-logs-rules.md): reading a detection rule and the alerts it triggers
- [Incident Report Analysis](google-cyber-cert/incident-report-analysis-icmp-flood.md): an ICMP flood worked through the NIST CSF

## Projects

| Project | What it is |
| :-- | :-- |
| [Phishing Triage Helper](projects/phishing-triage-helper.md) | Rates a suspicious email, shows the red flags, and drafts an alert ticket. Made with Google AI Studio. [Try it](https://phishing-triage-helper.ai.studio/) |

## Google Cybersecurity Certificate

| Activity | What it covers |
| :-- | :-- |
| [Botium Toys: Controls and Compliance Checklist](google-cyber-cert/botium-toys-controls-compliance-checklist.md) | Internal security audit: controls, PCI DSS / GDPR / SOC compliance, and what to fix first |
| [Network Traffic Analysis: Incident Report](google-cyber-cert/network-traffic-analysis-incident-report.md) | A tcpdump log with a "udp port 53 unreachable" error, the likely causes, and next steps |
| [Network Attack Incident Report: SYN Flood](google-cyber-cert/network-attack-incident-report-syn-flood.md) | Spotting a SYN flood in a Wireshark log and explaining how it takes a server down |
| [Security Incident Report: Redirected Web Traffic](google-cyber-cert/security-incident-report-brute-force.md) | A redirect to a second domain in a tcpdump log, and account lockout as a brute force fix |
| [Security Risk Assessment: Network Hardening](google-cyber-cert/security-risk-assessment-network-hardening.md) | Shared passwords, no MFA, and unfiltered firewalls after a breach, and how to fix them |
| [Incident Report Analysis: ICMP Flood and the NIST CSF](google-cyber-cert/incident-report-analysis-icmp-flood.md) | An ICMP flood through an unconfigured firewall, worked through the five NIST CSF functions |
| [Linux File Permissions: Manage Authorization](google-cyber-cert/linux-file-permissions-manage-authorization.md) | Reading permission strings with ls -la and fixing them with chmod |
| [Add and Manage Users with Linux Commands](google-cyber-cert/add-manage-users-linux.md) | Creating, modifying, and removing user accounts with useradd, usermod, chown, userdel, and groupdel, including primary vs. supplementary groups |
| [Perform a SQL Query](google-cyber-cert/perform-sql-query.md) | Retrieving and sorting data in MariaDB with SELECT, FROM, and ORDER BY to review login activity |
| [Filter a SQL Query](google-cyber-cert/filter-sql-query.md) | Filtering records with WHERE, exact matches, and LIKE with the % wildcard |
| [Apply More Filters in SQL](google-cyber-cert/apply-more-filters-sql.md) | Comparison operators and BETWEEN to filter login attempts by date, time, and event ID |
| [Apply Filters to SQL Queries](google-cyber-cert/apply-filters-to-sql-queries.md) | Combining AND, OR, NOT, and LIKE to investigate failed logins and pick out employee machines needing security updates |
| [Complete a SQL Join](google-cyber-cert/complete-sql-join.md) | Combining tables with INNER, LEFT, and RIGHT JOINs on shared columns |
| [Risk Register: Commercial Bank](google-cyber-cert/risk-register-bank.md) | Scoring five risks to a bank's funds by likelihood and severity (Likelihood x Impact = Risk) to set priorities |
| [Data Leak Worksheet: Least Privilege](google-cyber-cert/data-leak-least-privilege.md) | How a mis-shared folder link leaked data, and how NIST SP 800-53 AC-6 would have helped |
| [Decrypt an Encrypted Message](google-cyber-cert/decrypt-encrypted-message.md) | Breaking a Caesar cipher with tr, then decrypting an AES-256-CBC file with openssl, plus finding hidden files with ls -a |
| [Create Hash Values](google-cyber-cert/create-hash-values.md) | Generating SHA-256 hashes with sha256sum, redirecting them to files, and comparing them with cmp to show two look-alike files are different |
| [Access Control Worksheet: Payroll Incident](google-cyber-cert/access-control-worksheet.md) | Tracing a fraudulent payroll deposit to a former contractor's account that was never disabled |
| [Parking Lot USB Exercise](google-cyber-cert/parking-lot-usb-exercise.md) | What an attacker could do with a USB drive found in a parking lot, and how to lower the risk |
| [PASTA Threat Model: Sneaker App](google-cyber-cert/pasta-threat-model-sneaker-app.md) | Threat modeling a buy-and-sell sneaker app through all seven PASTA stages |
| [Incident Handler's Journal: Ransomware](google-cyber-cert/incident-handlers-journal-ransomware.md) | A ransomware attack on a small clinic, written up with the 5 W's |
| [Wireshark vs. tcpdump: Comparing Protocol Analyzers](google-cyber-cert/wireshark-vs-tcpdump-comparison.md) | When to use each one, and what they have in common |
| [Pyramid of Pain: Analyzing a Malicious File with VirusTotal](google-cyber-cert/pyramid-of-pain-virustotal.md) | Looking up a malicious file hash and sorting the indicators by how hard they are to change |
| [Phishing Playbook: Escalating a Malicious Attachment Alert](google-cyber-cert/phishing-playbook-alert-ticket.md) | Working a phishing alert with a playbook and deciding to escalate it |
| [Analyze Your First Packet with Wireshark](google-cyber-cert/analyze-first-packet-wireshark.md) | Reading a packet capture layer by layer and using display filters for IP, MAC, DNS, and web traffic |
| [Examine Alerts, Logs, and Rules with Suricata](google-cyber-cert/suricata-alerts-logs-rules.md) | Reading a custom rule, triggering it on a capture, and analyzing fast.log and eve.json with jq |
| [Assign Python Variables](google-cyber-cert/assign-python-variables.md) | Variables, data types with type(), and comparing login attempts to a limit |
| [Create a Conditional Statement](google-cyber-cert/create-conditional-statement.md) | if, elif, and else with or, and, and in to check systems, approved users, and login hours |
| [Create Loops](google-cyber-cert/create-loops.md) | for and while loops, break, checking IPs against an allow list, and generating employee IDs |
| [Define and Call a Function](google-cyber-cert/define-call-function.md) | Writing and calling functions, and joining a username list into one string |
| [Create More Functions](google-cyber-cert/create-more-functions.md) | sorted(), max(), parameters, return values, and a login ratio alert |
| [Work with Strings in Python](google-cyber-cert/work-with-strings-in-python.md) | str(), len(), concatenation, indexing, slicing, and .index() on IDs and URLs |
| [Develop an Algorithm](google-cyber-cert/develop-an-algorithm.md) | A login check that matches approved users to their assigned devices |
| [Use Regular Expressions to Find Patterns](google-cyber-cert/regular-expressions-find-patterns.md) | Pulling device IDs and IP addresses from logs with re.findall() and flagging suspicious ones |
| [Import and Parse a Text File](google-cyber-cert/import-parse-text-file.md) | Reading, writing, and appending to files, and splitting a log into a list |
| [Create Another Algorithm](google-cyber-cert/create-another-algorithm.md) | Taking IPs off an allow list file and wrapping it in an update_file() function |
| [Algorithm for File Updates in Python](google-cyber-cert/algorithm-for-file-updates-python.md) | The full write-up of the allow list script, step by step |
| [Security Organization Worksheet](google-cyber-cert/security-organization-worksheet.md) | Comparing CSA, ISC2, and OWASP against my interests in cloud security, incident response, and AI security |

## TryHackMe

| Room | What it covers |
| :-- | :-- |
| [Computer Types](tryhackme/computer-types.md) | Direct-use vs. behind-the-scenes computers: servers, IoT, embedded systems |
| [Client-Server Basics](tryhackme/client-server-basics.md) | Client-server model, ports, protocols, DNS, HTTP requests in browser dev tools |
| [Virtualisation Basics](tryhackme/virtualisation-basics.md) | Hypervisors, VM isolation, and why it matters for security |
| [Operating Systems: Introduction](tryhackme/operating-systems-introduction.md) | Kernel space vs. user space, GUI vs. CLI |
| [Linux CLI Basics](tryhackme/linux-cli-basics.md) | Navigating and searching a Linux filesystem, system recon commands |
| [Windows CLI Basics](tryhackme/windows-cli-basics.md) | Command Prompt navigation, file search, system and network recon |
| [Data Encoding](tryhackme/data-encoding.md) | ASCII, ISO-8859, Unicode, UTF-8/16/32 |
| [Python: Simple Demo](tryhackme/python-simple-demo.md) | Variables, conditionals, and loops via a number-guessing game |
| [JavaScript: Simple Demo](tryhackme/javascript-simple-demo.md) | Variables, conditionals, and loops in a JavaScript game, compared with the Python version |
| [Database SQL Basics](tryhackme/database-sql-basics.md) | Tables, rows, and columns, and querying data with SELECT, FROM, WHERE, and ORDER BY |
| [What is Networking?](tryhackme/what-is-networking.md) | Networks and the Internet, IP vs MAC addresses, MAC spoofing, ping and ICMP |
| [Intro to LAN](tryhackme/intro-to-lan.md) | Star, bus, and ring topologies, switches vs routers, subnetting, ARP, and DHCP |
| [OSI Model](tryhackme/osi-model.md) | The seven OSI layers, their roles, and key protocols such as TCP, UDP, OSPF, and DNS |
| [Packets & Frames](tryhackme/packets-and-frames.md) | Packets vs frames, TCP three-way handshake, UDP, and common ports |
| [Extending Your Network](tryhackme/extending-your-network.md) | Port forwarding, stateful vs stateless firewalls, VPNs, switches, routers, and VLANs |
| [DNS in Detail](tryhackme/dns-in-detail.md) | Domain hierarchy, DNS record types (A, AAAA, CNAME, MX, TXT), and how a DNS request is resolved |
| [HTTP in Detail](tryhackme/http-in-detail.md) | URLs, requests and responses, methods, status codes, headers, and cookies |
| [How Websites Work](tryhackme/how-websites-work.md) | HTML and JavaScript on the front end, sensitive data exposure, and HTML injection |
| [The CIA Triad](tryhackme/the-cia-triad.md) | Confidentiality, integrity, and availability, and classifying security incidents by pillar |
| [Cryptography Concepts](tryhackme/cryptography-concepts.md) | Plaintext, ciphertext, and keys, symmetric vs asymmetric encryption, and hybrid use in HTTPS |
| [Become a Hacker](tryhackme/become-a-hacker.md) | Offensive security basics, the ethical hacker role, enumeration, and dictionary attacks |
| [Search Skills](tryhackme/search-skills.md) | Shodan, VirusTotal, CVE/CVSS, man pages, and GitHub as places to find information |
| [Linux Fundamentals Part 1](tryhackme/linux-fundamentals-part-1.md) | whoami, ls, cd, cat, find, grep, and the &, &&, >, and >> operators |
| [Linux Fundamentals Part 2](tryhackme/linux-fundamentals-part-2.md) | SSH, hidden files, man pages, file management, key Linux directories, and switching users |
| [Linux Fundamentals Part 3](tryhackme/linux-fundamentals-part-3.md) | nano, wget and scp, processes and systemctl, cron, apt packages, and reading logs |
| [Windows Fundamentals 1](tryhackme/windows-fundamentals-1.md) | NTFS vs. FAT, System32, users and groups, UAC, and Task Manager |
| [Windows Fundamentals 2](tryhackme/windows-fundamentals-2.md) | MSConfig, Computer Management, Event Viewer, System Information, Resource Monitor, and the Registry |
| [Windows Fundamentals 3](tryhackme/windows-fundamentals-3.md) | Windows Update, Defender, firewall profiles, SmartScreen, BitLocker, and Volume Shadow Copy |
| [Active Directory Basics](tryhackme/active-directory-basics.md) | Domains, domain controllers, OUs, GPOs, Kerberos vs. NetNTLM, and trusts |
| [Windows Command Line](tryhackme/windows-command-line.md) | System, network, file, and process commands in cmd, plus ipconfig, netstat, tasklist, and sfc |
| [Windows PowerShell](tryhackme/windows-powershell.md) | Cmdlets, piping and filtering, and pulling system and network info |
| [Linux Shells](tryhackme/linux-shells.md) | Bash, Fish, and Zsh compared, plus writing and debugging bash scripts |
| [Networking Concepts](tryhackme/networking-concepts.md) | OSI and TCP/IP models, IP addressing, UDP vs TCP, and using Telnet by hand |
| [Networking Essentials](tryhackme/networking-essentials.md) | DHCP, ARP, ICMP, routing, and NAT, read from tshark and tcpdump captures |
| [Networking Core Protocols](tryhackme/networking-core-protocols.md) | DNS, WHOIS, HTTP, FTP, SMTP, POP3, and IMAP: default ports, main commands, and using them by hand over telnet |
| [Networking Secure Protocols](tryhackme/networking-secure-protocols.md) | TLS, SSH, SFTP/FTPS, and VPNs, plus decrypting captured TLS traffic in Wireshark with a session key log |
| [Wireshark: The Basics](tryhackme/wireshark-the-basics.md) | Wireshark panes, packet dissection, finding and exporting packets, Expert Info, display filters, and Follow Stream |
| [Tcpdump: The Basics](tryhackme/tcpdump-the-basics.md) | Capturing, saving, and filtering packets from the command line, including TCP flags |
| [Nmap: The Basics](tryhackme/nmap-the-basics.md) | Host discovery, port scan types, service and OS detection, timing, and output formats |
| [Cryptography Basics](tryhackme/cryptography-basics.md) | Key terms, the Caesar cipher, symmetric vs. asymmetric encryption, XOR, and modulo |
| [Public Key Cryptography Basics](tryhackme/public-key-cryptography-basics.md) | RSA, Diffie-Hellman, SSH keys, digital signatures, certificates, and GPG |
| [Offensive Security Intro](tryhackme/offensive-security-intro.md) | Finding hidden pages with dirb and exploiting an unprotected admin panel |
| [Defensive Security Intro](tryhackme/defensive-security-intro.md) | Tracing an attacker by source IP in logs and blocking it at the firewall |
| [Inside a Computer System](tryhackme/inside-a-computer-system.md) | Core hardware components and how they work together |
| [Cloud Computing Fundamentals](tryhackme/cloud-computing-fundamentals.md) | IaaS, PaaS, and SaaS, and public, private, and hybrid cloud |
| [Data Representation](tryhackme/data-representation.md) | Binary, hex, octal, and RGB color |
| [Putting It All Together](tryhackme/putting-it-all-together.md) | How a web request passes through load balancers, CDNs, WAFs, web servers, and databases |
| [Become a Defender](tryhackme/become-a-defender.md) | Blue Team basics: visibility, prevention, detection, mitigation, and layered defense |

I leave out room answers and flags so I don't spoil them.
