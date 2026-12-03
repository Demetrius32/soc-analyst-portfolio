# Linux Server Hardening: Exploit, Fix, Re-test

> Pulled password hashes off a weak Ubuntu server through anonymous FTP and cracked them, then removed duplicate root accounts and insecure services.

**Skills:** Linux hardening · Password hash cracking (to show risk) · Account auditing · Service hardening · sudo / least privilege

**Tools:** Nmap, FTP, John the Ripper, SSH, Telnet, smbclient, Ubuntu

## Scenario
An Ubuntu server exposes FTP, Telnet, SMB and root SSH, and has a hidden second UID-0 account. Show the impact, then harden it.

## What I did
1. **Enumerate services**
   ```
   nmap -A 192.168.1.25
   ```
2. **Grab passwd/shadow through FTP and crack the hashes**
   ```
   ftp> get passwd
   ftp> get shadow
   john shadow
   ```
3. **Show the risky access paths (root SSH, Telnet, writable SMB share)**
   ```
   ssh -l root 192.168.1.25
   telnet 192.168.1.25
   smbclient -L \\\\192.168.1.25
   ```
4. **Harden: check sudo, find and remove extra UID-0 accounts, reset passwords**
   ```
   id student
   sudo cat /etc/passwd | grep "x:0"
   sudo userdel --force toor
   sudo passwd student
   ```
5. **Remove FTP, Telnet and the default web server, then re-scan**
   ```
   nmap 192.168.1.25
   ```

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- Any account with UID 0 is root, so look for duplicates.
- Weak passwords plus an exposed shadow file means full compromise.
- Telnet and FTP shouldn't be running on a modern server.

## Why this matters for a SOC analyst
Linux is all over the enterprise, so knowing how it gets compromised helps triage alerts on those hosts.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
