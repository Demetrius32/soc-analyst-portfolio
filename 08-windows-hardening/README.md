# Windows Server Hardening: Exploit, Fix, Re-test

> Broke into an unhardened Windows Server over SMB with Metasploit, locked it down, then confirmed the same attack failed.

**Skills:** System hardening · Attack surface reduction · Account management · Exploit validation · Defense in depth

**Tools:** Nmap, smbclient, Metasploit, Windows Server, net user / net localgroup

## Scenario
A Windows server has anonymous FTP, a default web server, an enabled Guest account and an SMB vulnerability. Prove the risk, fix it, and prove the fix.

## What I did
1. **Recon the target**
   ```
   nmap 192.168.1.100
   smbclient -L \\\\192.168.1.100
   ```
2. **Show anonymous FTP allows file uploads**
   ```
   ftp 192.168.1.100
   ```
3. **Exploit SMB with Metasploit (a rogue admin account gets created)**
   ```
   msfdb init
   msfconsole
   # net user hacker P@ssw0rd /add
   # net localgroup administrators hacker /add
   ```
4. **Harden: remove FTP/default web server, disable Guest and rogue accounts**
   ```
   net user guest /active:no
   net user hacker /active:no
   net localgroup administrators
   ```
5. **Re-run the exploit and confirm it fails**
   ```
   nmap 192.168.1.100
   ```

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- Every unused service is attack surface, so turn it off.
- Check the local Administrators group for accounts that shouldn't be there.
- Re-testing after a fix is the only way to know the fix worked.

## Why this matters for a SOC analyst
Knowing what attackers abuse (SMB, anonymous FTP, rogue admin accounts) makes alerts easier to read and remediation recommendations better.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
