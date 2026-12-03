# Incident Response: Live Triage of a Compromised Windows Host

> Ran a first-responder evidence collection on a suspicious Windows server: system state, connections, processes, users, and a full RAM capture.

**Skills:** Incident response · Volatile evidence collection · Order of volatility · Windows CLI forensics · Documentation / chain of custody

**Tools:** Windows CMD, netstat, tasklist, systeminfo, DumpIt

## Scenario
A server was reported acting strangely, with command windows popping up. As the responder, collect volatile evidence before anything changes, and log it all to one report file.

## What I did
1. **Start the response log with date, time, responder and host**
   ```
   date /t > response.txt
   time /t >> response.txt
   echo Responder: Demetrius Couillard >> response.txt
   hostname >> response.txt
   ```
2. **Capture network state**
   ```
   ipconfig /all >> response.txt
   netstat -an >> response.txt
   netstat -anob >> response.txt
   ```
3. **Capture processes and loaded modules**
   ```
   tasklist /m >> response.txt
   ```
4. **Capture system, user and admin group info**
   ```
   systeminfo >> response.txt
   net users >> response.txt
   net localgroup administrators >> response.txt
   ```
5. **Grab a full memory image for deeper analysis**
   ```
   dumpit
   ```

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- Collect the most volatile evidence (RAM, connections, processes) first, because a reboot wipes it.
- Appending every command to one file with >> gives you a timestamped record you can hand off.
- netstat -anob ties each connection to a process and PID, which is usually where you find the bad process.

## Why this matters for a SOC analyst
Tier 1/2 escalation work: first-response collection, then handing clean evidence to IR or forensics.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
