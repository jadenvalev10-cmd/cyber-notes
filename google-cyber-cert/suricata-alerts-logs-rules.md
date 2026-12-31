# Examine Alerts, Logs, and Rules with Suricata

Practice activity from the Google Cybersecurity Certificate, 2026-11-28

## Situation

In this lab I played a security analyst monitoring a company network. I had a Linux shell, a packet capture (sample.pcap) and a rules file (custom.rules) to use with Suricata, an open-source IDS, IPS and network analysis tool.

## Task

Examine a custom Suricata rule, trigger it against the packet capture, and analyze the alerts in fast.log and eve.json.

## Action

### Task 1: Examine a custom rule

- Viewed the rule with `cat custom.rules`. It has three parts: action, header and rule options.
- Action: `alert` generates an alert, `drop` alerts and drops the traffic (IPS mode only), `pass` allows it, `reject` blocks it and sends a TCP reset.
- Header: `http $HOME_NET any -> $EXTERNAL_NET any`, meaning HTTP traffic going from the home network to the external network.
- Options: `msg` is the alert text, `flow:established,to_server` matches client-to-server packets, `content:"GET"` looks for GET, `sid` is the rule's ID and `rev` its version.
- By default Suricata processes rules as pass, drop, reject, then alert.

### Task 2: Trigger the rule

- Confirmed /var/log/suricata was empty, then ran `sudo suricata -r sample.pcap -S custom.rules -k none`. `-r` reads the capture, `-S` uses my rules file, `-k none` disables checksum checks.
- Four new files appeared, including fast.log and eve.json. I viewed the alerts in fast.log.

### Task 3: Examine eve.json

- The raw file was hard to read, so I formatted it with `jq . eve.json | less`.
- Pulled specific fields with `jq -c "[.timestamp,.flow_id,.alert.signature,.proto,.dest_ip]"`.
- Filtered one network flow with `jq "select(.flow_id==X)"`, where X is a real flow ID.

## Result

The rule triggered two "GET on wire" alerts over TCP. The detailed output showed an HTTP GET from curl to opensource.google.com, which returned a 301 redirect. I practiced reading a rule, testing it and digging into the logs.

## Key terms

- **Signature/rule:** the conditions and action used to detect traffic
- **fast.log:** quick one-line alerts; deprecated, so not for incident response or threat hunting
- **eve.json:** Suricata's standard log, with detailed events in JSON
- **jq:** command-line tool for reading and filtering JSON
- **flow_id:** ID shared by logs in the same network flow
