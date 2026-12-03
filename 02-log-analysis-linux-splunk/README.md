# Log Analysis with Linux CLI & Splunk

> Parsed an FTP server log from the command line and in Splunk to find failed vs successful logins and the IPs behind them.

**Skills:** Log parsing · grep / gawk / sort / uniq pipelines · Splunk search · Authentication event analysis

**Tools:** Splunk, Kali Linux, grep, gawk, sort, uniq, head, tail, wc

## Scenario
An FTP server log (IIS format) needs reviewing for login activity. Do it two ways, raw CLI and SIEM, and confirm they agree.

## What I did
1. **Size up the log**
   ```
   wc -l ex191112.log
   head -n 25 ex191112.log
   tail -n 16 ex191112.log
   ```
2. **Search for specific events: FTP code 230 = successful login, 530 = failed login**
   ```
   cat ex191112.log | grep "PASS - 230"
   cat ex191112.log | grep Microsoft
   ```
3. **Count events per field to find top talkers**
   ```
   cat ex191112.log | gawk '{print $1}' | sort | uniq -c
   cat ex191112.log | gawk '{print $3,$4,$5}' | sort | uniq -c
   cat ex191112.log | gawk '{print $5}' | sort | uniq -c
   ```
4. **Ingest the same log into Splunk (Add Data > Upload) and search it**
   ```
   530
   230
   ```

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- A grep | gawk | sort | uniq -c pipeline gives you a quick frequency count without a SIEM.
- Splunk returns the same answer faster and at scale, and makes it easy to pivot on a field.
- A pile of 530s (failed logins) from one IP followed by a 230 (success) is what a brute-force attack looks like.

## Why this matters for a SOC analyst
Core SIEM work: writing searches, investigating authentication alerts, and checking results against the raw logs.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
