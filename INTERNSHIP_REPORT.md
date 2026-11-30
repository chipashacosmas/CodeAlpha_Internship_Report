# CodeAlpha Cybersecurity Internship – Full Portfolio Report

**Internship ID:** `CA/DF1/324898`  
**Student:** Chipasha Cosmas  
**Date:** 2026‑11‑30

---

## Overview
This report consolidates the three completed CodeAlpha tasks, their objectives, implementation details, test results, and demo links. All source code is publicly available on GitHub.

---

## Task 1 – Basic Network Sniffer
- **Repository:** https://github.com/chipashacosmas/CodeAlpha_BasicNetworkSniffer
- **Description:** Python packet‑capture utility built with Scapy. Captures live IPv4/IPv6 traffic, logs headers, payload preview, and writes a CSV summary.
- **Key Features:**
  - Interface enumeration with IPv4 address display
  - Optional packet‑count limit (default unlimited)
  - Real‑time terminal view with protocol statistics
  - CSV export (`captured_packets.csv`)
- **Demo:** 60‑second screen capture showing live packet capture, termination with `Ctrl‑C`, and the session summary.
- **Test Results:** Captured 181 packets (80 % TCP, 20 % UDP) totaling ~100 KB. CSV saved at `captured_packets.csv`.

---

## Task 2 – PhishShield (Phishing Awareness Training)
- **Repository:** https://github.com/chipashacosmas/CodeAlpha_PhishingAwarenessTraining
- **Description:** Interactive web‑based platform teaching phishing detection. Includes learning modules, a sandbox email‑simulator, a quiz, real‑world case studies, and an incident‑response playbook.
- **Key Features:**
  - Five‑tab UI (Modules, Simulator, Quiz, Case Studies, Playbook)
  - Dynamic email scenario inspection with red‑flag highlights
  - Auto‑generated completion certificate (PDF printable)
- **Demo:** 90‑second browser recording navigating a module, running the PhishLab scenario, completing two quiz questions, and displaying the certificate.
- **Test Results:** All UI components load without errors; quiz yields a passing score; certificate contains correct name, internship ID, and date.

---

## Task 3 – AuditShield (Secure Coding Review)
- **Repository:** https://github.com/chipashacosmas/CodeAlpha_SecureCodingReview
- **Description:** Custom static‑analysis tool (`scanner/static_auditor.py`) that scans a Flask app for common CWE‑type vulnerabilities.
- **Vulnerable App Findings (10):**
  1. Hard‑coded secret (CWE‑798) – lines 17, 18, 36
  2. SQL injection via f‑string (CWE‑89) – line 36
  3. Plaintext password comparison (CWE‑256) – line 36
  4. MD5 hashing (CWE‑328) – line 43
  5. OS command injection (`shell=True`) (CWE‑78) – line 52
  6. Path traversal via raw file send (CWE‑22) – line 66
  7. Insecure deserialization (`pickle.loads`) (CWE‑502) – line 73
  8. Flask debug mode enabled (CWE‑215) – line 79
- **Remediated App Findings:** **0** – all issues fixed.
- **Demo (textual):** Terminal run of the auditor on both code bases, showing the 10 findings and then confirming a clean scan.

---

## Demonstration Media
- **Task 1 video:** *[Link to video file – to be uploaded to LinkedIn]*
- **Task 2 video:** *[Link to video file – to be uploaded to LinkedIn]*
- **Task 3 screenshot:** Terminal output of the static auditor (vulnerable vs. remediated).

---

## LinkedIn Post Summary
A concise LinkedIn post (see draft in the repository) links all three GitHub repos, embeds the two demo videos, and tags `@CodeAlpha`.

---

## Conclusion
All three assignments meet or exceed the internship requirements:
- Functional, documented codebases with public GitHub repos.
- Demonstrable security‑oriented outcomes (packet analysis, phishing awareness, secure coding).
- Ready for final submission via the CodeAlpha WhatsApp group.

*Prepared by Chipasha Cosmas*
