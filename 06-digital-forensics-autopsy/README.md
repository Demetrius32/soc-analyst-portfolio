# Digital Forensics with Autopsy

> Opened a forensic disk image (E01) in Autopsy, built a case, and recovered deleted files and keyword hits.

**Skills:** Disk forensics · Case management · Deleted file recovery · Keyword / regex searching · Evidence integrity (hashing)

**Tools:** Autopsy, The Sleuth Kit, E01 forensic images

## Scenario
Investigators hand over a bit-for-bit image of a suspect drive. Build a case, verify the image, and find the evidence.

## What I did
1. **Create a new case (case name, number, examiner)**
   ```
   Case: NTFS Capture | Base dir: H:\Case
   ```
2. **Add the forensic image as a data source**
   ```
   Data source: Image File > H:\flags.E01
   ```
3. **Review the file tree, including deleted files (marked with a red X)**
4. **Run keyword lists and regex searches to find evidence**

## Evidence
_Screenshots and a screen-recorded walkthrough are being added as I re-run this lab._

## Key takeaways
- Forensics always works on an image, never the original drive, and hashes prove the image wasn't changed.
- Deleted doesn't mean gone; Autopsy recovers files until they're overwritten.
- Keyword and regex searches turn a whole drive into something you can search.

## Why this matters for a SOC analyst
Supports IR and insider-threat cases, plus the evidence-handling basics a SOC needs.

## Video walkthrough
▶️ _Coming soon (link will go here)_

---
Done in an isolated lab environment as part of my cybersecurity bootcamp. Mapped to CEH exam objectives. All offensive techniques were run only against lab systems I was authorized to test.
