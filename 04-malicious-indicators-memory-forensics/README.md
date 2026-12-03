# Finding Indicators of Compromise + Memory Forensics with Volatility

> Hunted for IOCs on a live Windows box (connections, processes, persistence), then analyzed a RAM dump with Volatility and reviewed the related traffic in Wireshark.

**Skills:** IOC hunting · Persistence analysis · Memory forensics · Sysinternals · Volatility

**Tools:** netstat, PsList, Process Explorer, Autoruns, DumpIt, Volatility 2.5, Wireshark

## Scenario
A Windows server may be compromised. Find the indicators on the live system, then confirm them from a memory image.

## What I did
1. **Narrow connections to established, non-local traffic**
   ```
   netstat -an | find "ESTABLISHED" | find /v "fe80" | find /v "::1"
   netstat -ano | find "ESTABLISHED" | find /v "fe80" | find /v "::1"
   ```
2. **Map PIDs to processes and check what runs at startup**
   ```
   pslist
   procexp
   autoruns
   ```
3. **Capture RAM**
   ```
   dumpit
   ```
4. **Analyze the memory image**
   ```
   volatility --profile=Win2008SP1x86 pslist -f memory.raw
   volatility --profile=Win2008SP1x86 netscan -f memory.raw
   ```
5. **Review the matching network traffic in Wireshark**

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- Chaining find /v filters strips out IPv6 link-local and loopback noise so you only see real connections.
- Autoruns shows persistence, meaning anything that comes back after a reboot.
- Memory analysis (pslist, netscan) can surface activity that's hidden on the live box.

## Why this matters for a SOC analyst
Threat hunting and alert validation: proving or ruling out compromise and extracting IOCs to block.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
