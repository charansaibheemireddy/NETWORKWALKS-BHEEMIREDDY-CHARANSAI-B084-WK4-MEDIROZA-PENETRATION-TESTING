# Mediroza General Hospital — Web Application Penetration Testing Lab

## Overview
This repository documents an authorized end-to-end penetration testing and digital forensics assessment conducted on the **Mediroza General Hospital** patient portal. The engagement demonstrates how chaining a classic authentication bypass with weak document security and forgotten metadata can lead to full database exposure.

## Tools & Technologies
* **Web & Recon:** Browser, `wget`, `grep`
* **Hash Extraction & Cracking:** Networkwalks Hash Calculator, Networkwalks Dictionary Attack Lab
* **PDF Decryption & Forensics:** `qpdf`, `exiftool`
* **Environment:** Kali Linux

---

## Attack Chain & Findings

### 1. Initial Access — SQL Injection Authentication Bypass
* **Target:** `patient/login.php`
* **Finding:** Testing the login form revealed an unhandled `mysqli_query()` SQL syntax error, confirming a SQL injection vulnerability.
* **Impact:** Bypassed authentication without valid credentials to access the **My lab reports** dashboard and download three confidential, password-protected patient pathology PDFs (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`).

### 2. Cryptographic Analysis & PDF Decryption
* Extracted `$pdf$` (R3 / V2 / 128-bit) hashes from the encrypted reports using the **Networkwalks Hash Calculator**.
* **Dictionary Attack Results:**
  * `patient_report_1.pdf` (S. Dlamini) → Cracked: `123456`
  * `patient_report_2.pdf` (P. Reddy) → Cracked: `password`
  * `patient_report_3.pdf` (E. Thompson) → Exhausted standard 100-word dictionary; decrypted using `qpdf` (`!@#$%^&`).

### 3. Metadata Forensics & Critical Data Exposure
* Inspected the decrypted third report (`report3_open.pdf`) using `exiftool`.
* **Clue Discovered:**
  * **Author:** `j.malik`
  * **Comments:** `DB backup moved to /old before site migration, do not delete`
* Navigated to `medirozahospital.com/old/`, which had directory listing enabled, exposing `mediroza_db_backup_2019.sql`.
* Downloaded the SQL backup via `wget` and verified sensitive internal records (including staff roles, emails, phone numbers, and salaries) using `grep`.

---

## Remediation Recommendations
1. **Use Parameterized Queries:** Replace raw `mysqli_query()` string concatenation with prepared statements to prevent SQL injection.
2. **Enforce Strong Encryption & Passwords:** Avoid weak dictionary passwords on confidential patient documents.
3. **Sanitize Document Metadata:** Strip internal comments, author names, and server paths from PDFs before publishing.
4. **Secure Server Directories:** Disable directory indexing (`Options -Indexes`) and remove legacy database backups (`/old/`) from public web roots.

---
*Disclaimer: All testing was performed strictly within an authorized cybersecurity training lab environment.*
