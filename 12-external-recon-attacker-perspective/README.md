# External Reconnaissance: The Attacker's View

> Banner-grabbed and Nmap-scanned an organization from the WAN, pulled credentials, and got in over RDP. Done to understand what defenders are up against.

**Skills:** Reconnaissance · Banner grabbing · Service enumeration · Penetration testing phases · Attacker TTPs

**Tools:** Nmap, Netcat, Telnet, John the Ripper, RDP, Kali Linux

## Scenario
Act as an external attacker against www.campus.edu to see what an organization leaks to the internet.

## What I did
1. **Grab banners from exposed services**
   ```
   nc www.campus.edu 21
   telnet www.campus.edu 23
   telnet www.campus.edu 25
   nc www.campus.edu 80
   telnet www.campus.edu 110
   ```
2. **Fingerprint services and versions with Nmap scripts**
   ```
   nmap www.campus.edu
   nmap -sV -sC www.campus.edu -p 21
   nmap -sV -sC www.campus.edu -p 23
   ```
3. **Use leaked info to get in, read /etc/shadow, crack the admin hash**
   ```
   john shadow
   ```
4. **Log in to the Windows server over RDP with the recovered credentials**

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- Service banners can leak versions, hostnames and sometimes credentials.
- The attack chain goes recon > scanning > gaining access > maintaining access > covering tracks.
- Knowing each phase tells a SOC analyst where to look for it in the logs.

## Why this matters for a SOC analyst
Thinking like an attacker makes it easier to spot recon and initial-access activity early in the alert queue.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
