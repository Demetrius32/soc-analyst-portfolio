# Network Traffic Analysis with Wireshark & NetworkMiner

> Filtered a packet capture down to individual protocols, spotted insecure clear-text traffic, and pulled files out of HTTP sessions.

**Skills:** Packet analysis · Wireshark display filters · Protocol identification (TCP/UDP/ICMP/ARP/DNS) · Spotting clear-text protocols · File carving from traffic

**Tools:** Wireshark, NetworkMiner, Kali Linux

## Scenario
A SOC analyst gets handed a .pcap and has to answer fast: what's talking, over what protocols, and is anything sensitive going over the wire unencrypted.

## What I did
1. **Split IPv4 vs IPv6 and isolate multicast/broadcast**
   ```
   ipv6
   ip and !ipv6
   ip.addr == 224.0.0.0/8
   ip.addr == 172.16.200.255
   ```
2. **Break traffic out by protocol**
   ```
   icmp
   arp
   tcp
   udp
   dns
   ```
3. **Hunt for clear-text / legacy services an attacker could sniff**
   ```
   ftp
   telnet
   pop
   smtp
   http
   tcp.port == 7     # echo
   tcp.port == 13    # daytime
   tcp.port == 17    # quote of the day
   tcp.port == 19    # chargen
   ```
4. **Check remote-access and Windows file-sharing traffic**
   ```
   ssh
   rdp
   smb
   nbns
   ```
5. **Export files transferred over HTTP**
   ```
   File > Export Objects > HTTP > Save All
   ```
6. **Re-open the capture in NetworkMiner to auto-extract hosts, files and credentials**

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- Display filters are the fastest way to cut a huge capture down to what matters.
- FTP, Telnet, POP and plain HTTP send data (including logins) in clear text, so any of them showing up on a network is a finding.
- Wireshark's Export Objects and NetworkMiner can rebuild files straight out of traffic, which helps prove what left the network.

## Why this matters for a SOC analyst
Day-to-day SOC work: triaging IDS alerts, confirming whether data actually left the network, and flagging insecure protocols for remediation.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
