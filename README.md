# Mediroza General Hospital — Black-Box Penetration Testing Report

![Assessment Type](https://img.shields.io/badge/Assessment-Black--Box%20Pentest-0F2537?style=for-the-badge)
![Risk Posture](https://img.shields.io/badge/Overall%20Risk-CRITICAL-B91C1C?style=for-the-badge)
![Organization](https://img.shields.io/badge/Organization-Networkwalks-0D7377?style=for-the-badge)
![Batch](https://img.shields.io/badge/Batch-B084%20%7C%20Week%204-334155?style=for-the-badge)

## Author & Engagement Overview

* **Lead Security Analyst:** Kinza Abbasi
* **Organization / Academy:** Networkwalks
* **Program & Module:** Batch B084 — Week 4 Capstone Security Assessment
* **Target Scope:** `https://medirozahospital.com` (Mediroza General Hospital Web Infrastructure & Patient Portal)
* **Assessment Date:** November 26, 2026
* **Methodology:** OWASP Web Security Testing Guide (WSTG) & PTES (Black-Box)

---

## Executive Summary

A 5-day authorized **Black-Box Penetration Test** was performed against **Mediroza General Hospital** (`https://medirozahospital.com`) with zero prior internal knowledge or source code access. By chaining **SQL Injection**, **weak PDF cryptographic password hygiene**, and **unprotected server backup exposure**, full unauthorized access was achieved across both patient medical records and internal HR/corporate financial databases.

### Key Findings & Risk Matrix

| Finding ID | Vulnerability | Severity | CVSS v3.1 | Affected Asset | Impact Summary |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **VULN-01** *(M1)* | SQL Injection (Auth Bypass) & Verbose Error Disclosure | **CRITICAL** | `9.8` | `/patient-portal` | Bypassed login via `admin'--` to access restricted patient lab reports. |
| **VULN-02** *(M3)* | Sensitive Database Backup Exposure & Directory Listing | **CRITICAL** | `9.1` | `/old/mediroza_db_backup_2019.sql` | Exposed 30 employee salaries/National IDs (`ZAR 1,929,000` payroll) & 10 shareholders. |
| **VULN-03** *(M2)* | Weak PDF Password Policy & Legacy 128-bit RC4 Encryption | **HIGH** | `7.5` | Patient Lab Report PDFs | Dictionary attacks (`123456`, `!@#$%^&`) decrypted confidential patient pathology reports. |
| **VULN-04** *(Recon)* | Exposed Administrative Interface & Server Info Disclosure | **MEDIUM** | `5.3` | `/wp-admin`, `/robots.txt` | Increased attack surface for credential stuffing and directory enumeration. |

---

## Repository Structure

```text
Mediroza-Hospital-Pentest-Report/
├── README.md                                                                 # Project overview, executive summary & remediation roadmap
├── .gitignore                                                                # Standard OS/editor ignore rules
├── report/
│   └── Mediroza_Hospital_Penetration_Testing_Report_Kinza_Abbasi.docx        # Full formatted DOCX report with title page & proof
└── evidence/
    ├── Fig01_M1_SQLi_Error_Disclosure.png                                    # Milestone 1: Authentication Bypass via SQLi
    ├── ...
    └── Fig20_M3_Extracted_Shareholders_Table.png                             # Milestone 3: Database Backup Exposure via ffuf
```

---

## Technical Walkthrough (Milestones)

### Milestone 1 (M1): Patient Portal Authentication Bypass via SQL Injection `[CRITICAL]`
1. Submitted a single quote (`'`) into the Patient Portal login form, triggering a verbose `mysqli_query()` SQL syntax error.
2. Injected the authentication bypass payload `admin'--` into the Username field with an empty password.
3. Gained unauthorized access to the patient dashboard and downloaded three encrypted pathology PDFs (`LR-2024-1187`, `LR-2024-1192`, `LR-2024-1205`).

### Milestone 2 (M2): Cryptographic Hash Extraction & PDF Password Cracking `[HIGH]`
1. Extracted 128-bit RC4/MD5 `$pdf$` hashes from all three downloaded pathology PDFs.
2. Cracked Report 01 (`123456`) and Report 02 using the built-in 100-entry wordlist, and escalated to the custom `43,938`-entry wordlist to recover Report 03's password (`!@#$%^&` at attempt `1,906`).
3. Unlocked all three medical reports, confirming exposure of PII, patient IDs, referring doctors, and clinical lab results.

### Milestone 3 (M3): Hidden Backup Exposure via Directory Fuzzing `[CRITICAL]`
1. Performed directory enumeration using `ffuf` with both a custom wordlist and `/usr/share/wordlists/dirb/common.txt`, uncovering `/old/` (`HTTP 301`).
2. Verified directory listing (`HTTP 200`) on `/old/` and retrieved `mediroza_db_backup_2019.sql` via `wget`.
3. Parsed the SQL dump to reveal the complete `staff` table (30 employees, National IDs, contact details, monthly salaries in ZAR) and `shareholders` table (10 equity holders totaling 1,000,000 shares).

---

## Prioritized Remediation Roadmap

* **Immediate (< 24 Hours):**
  * Delete `/old/` and `mediroza_db_backup_2019.sql` from the public web root; move backups to private, encrypted storage.
  * Disable web server directory indexing globally (`Options -Indexes`).
  * Remediate SQL Injection using parameterized queries (`mysqli_prepare` / PDO) and disable production error display (`display_errors = Off`).
* **Short-Term (1–7 Days):**
  * Upgrade PDF encryption to **AES-256** with high-entropy, randomly generated per-patient passphrases.
  * Restrict `/wp-admin` via IP allowlisting/VPN, enforce MFA, and deploy WAF rate-limiting.
  * Rotate exposed credentials and initiate healthcare data privacy incident response procedures.

---

> **Disclaimer:** This assessment was conducted strictly within authorized educational and simulated capstone boundaries for **Networkwalks (Batch B084 — Week 4)**. All findings are documented solely for defensive security demonstration and remediation purposes.
