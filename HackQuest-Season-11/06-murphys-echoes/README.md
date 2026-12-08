# Murphy's Echoes — 300 points

![Points](https://img.shields.io/badge/Points-300-orange)
![Category](https://img.shields.io/badge/Category-Forensics%20%2F%20PCAP-blue)

## Flag

```
HQ11{a1e4d27be4f8ebbda966cf9904591403}
```

## Overview

Murphy, an engineer at Tesseract Relay, is suspected of leaking a secret code. The firewall inspects packet contents and saw nothing — the data was hidden in packet headers instead.

## Approach

1. Survey the capture in Wireshark (Statistics → Conversations / Protocol Hierarchy). ICMP payloads are all identical (`TESSERACT-RELAY-7 LINK KEEPALIVE`), DNS is unstructured noise — so the carrier must be a header field.
2. Filter for fragmented packets:
   ```
   ip.flags.mf == 1
   ```
   63 match: 74-byte pings, More Fragments set, non-zero fragment offsets, all `10.8.0.7` → `10.8.0.1`. (Disable IPv4 reassembly in Wireshark preferences so it doesn't stitch them together.)
3. Decode: Wireshark shows the offset in bytes (raw 13-bit field × 8). Dividing by 8 gives values 36–126 — printable ASCII. Each packet hides one character in its fragment offset.
4. Order them by IP Identification (Apply as Column, sort by ID). The IDs form three blocks; only the middle block (19712–19749) spells a flag-shaped string — the other two are decoys.
5. The middle block spells the flag above.

## Root cause

The exfiltration channel was a header field, not packet content — a content-inspecting firewall is blind to it. Fragment offsets are reassembly metadata; here each carried one ASCII character, with the IP ID as the sequence number. When payloads all look identical, look at the headers.

## Screenshots

![Murphy's Echoes — fragmented ping traffic](assets/screenshot-1.png)

![Murphy's Echoes — fragment offsets carrying the flag](assets/screenshot-2.png)
