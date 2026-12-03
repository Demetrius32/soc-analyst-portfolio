# Securing a pfSense Firewall

> Scanned a pfSense firewall from outside, closed unnecessary port forwards, and published only a secure service through NAT.

**Skills:** Firewall rules · NAT / port forwarding · External attack surface · Network segmentation

**Tools:** pfSense, Nmap, Zenmap

## Scenario
The company's edge firewall forwards too many ports to internal servers. Cut it down to only what's needed.

## What I did
1. **Baseline the external attack surface**
   ```
   nmap 203.0.113.100
   ```
2. **Review and remove unnecessary LAN rules and NAT port forwards**
   ```
   Firewall > Rules
   Firewall > NAT > Port Forward
   ```
3. **Add a NAT rule for a secure service only**
   ```
   Firewall > NAT > + (add port forward)
   ```
4. **Re-scan to confirm only the intended ports are open**
   ```
   nmap 203.0.113.100
   ```

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- Every port forward exposes an internal server to the internet.
- Scan from the outside, the way an attacker would.
- Always confirm firewall changes with a fresh scan.

## Why this matters for a SOC analyst
Firewall logs are one of the main SOC data sources, and reading them well means knowing how the rules work.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
