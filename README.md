# NETWORKWALKS-W4-B084
A full black-box penetration test conducted against Mediroza General Hospital's patient-facing web infrastructure (medirozahospital.com) under written client authorization.
Mediroza General Hospital — Penetration Testing & Vulnerability Assessment (Week 4)

Overview

This repository contains the formal penetration testing deliverable, technical findings, and redacted proof-of-exploitation artifacts for Mediroza General Hospital (https://medirozahospital.com), completed as the Week 4 Project under the Network Walks Internship Program (Batch B084).

All testing was conducted strictly within authorized scope boundaries under written client permission without denial-of-service or social engineering techniques.

Repository Structure

mediroza-pentest-report-week4/
├── README.md                                                     # Project overview, milestone summary & risk matrix
├── .gitignore                                                    # Prevents accidental commit of unredacted PII/artifacts
├── docs/
│   └── pentest_report.md                                         # Full Markdown version of the penetration testing report
├── report/
│   └── Mediroza_General_Hospital_Pentest_Report_Week4.docx       # Formatted executive DOCX report with embedded screenshots
└── evidence/
    ├── 01_robots_txt_disclosure.png                              # M1: Disallowed paths in robots.txt
    ├── 02_sitemap_xml_enumeration.png                            # M1: Public URL tree in sitemap.xml
    ├── 03_patient_directory_listing.png                          # M1: LiteSpeed directory indexing on /patient/
    ├── 04_patient_portal_login.png                               # M1: Patient Portal authentication endpoint
    ├── 05_sqli_syntax_error.png                                  # M1: Unhandled mysqli_query() SQL syntax error
    ├── 06_lab_reports_portal_access.png                          # M1: Authenticated dashboard & downloaded PDFs
    ├── 07_pdf1_hash_extraction.png                               # M2: $pdf$ hash extraction for patient_report_1.pdf
    ├── 08_pdf1_password_cracked.png                              # M2: Dictionary crack success for patient_report_1.pdf
    ├── 09_pdf2_hash_extraction.png                               # M2: $pdf$ hash extraction for patient_report_2.pdf
    ├── 10_pdf2_password_cracked.png                              # M2: Dictionary crack success for patient_report_2.pdf
    ├── 11_pdf3_hash_extraction.png                               # M2: $pdf$ hash extraction for patient_report_3.pdf
    ├── 12_pdf3_password_cracked.png                              # M2: Dictionary crack success for patient_report_3.pdf
    ├── 13_decrypted_pathology_report.png                         # M2: Decrypted pathology lab report proof
    └── 14_exposed_sql_backup_redacted.png                        # M3: Exposed SQL backup dump (PII redacted)



Engagement Details

Parameter

Detail

Client

Mediroza General Hospital

Target Domain

https://medirozahospital.com

Assessment Type

Full Black-Box Penetration Test

Program / Batch

Network Walks Internship Program — Batch B084 (Week 4)

Tester

Simra Mustafa Shaikh

Rules of Engagement

Target domain only; No social engineering; No Denial-of-Service (DoS)

Project Milestones & Key Findings

Milestone

Objective

Key Finding & Impact

M1 — Initial Access

Retrieve 3 confidential patient PDF lab reports

Enumerated /patient/ via robots.txt and open directory indexing; exploited SQL injection (' OR '1'='1) in /patient/login.php to bypass authentication and download patient_report_1.pdf, patient_report_2.pdf, and patient_report_3.pdf.

M2 — Data Extraction

Crack encryption on all 3 retrieved PDF reports

Extracted $pdf$2*3*128* hashes (PDF R3 / 128-bit RC4+MD5) and recovered plaintext passwords via dictionary attacks, exposing confidential clinical test results.

M3 — Privilege / Backup Enumeration

Locate staff salaries and shareholder details

Discovered unauthenticated MySQL backup /old/mediroza_db_backup_2019.sql containing internal staff payroll records and shareholder data.

M4 — Pentest Report

Deliver professional client report

Compiled Executive Summary, Scope & Methodology, Proof of Exploitation, Risk Ratings, and Remediation steps into report/ and docs/.

Vulnerability Summary & Risk Matrix

ID

Vulnerability

Affected Endpoint / File

Severity

VULN-01

SQL Injection Authentication Bypass

/patient/login.php

CRITICAL

VULN-02

Public Exposure of SQL Database Backup

/old/mediroza_db_backup_2019.sql

CRITICAL

VULN-03

Weak PDF Encryption & Dictionary Passwords

patient_report_[1-3].pdf

HIGH

VULN-04

Enabled Directory Listing & Sensitive Paths in robots.txt

/robots.txt, /patient/

MEDIUM

Remediation Highlights

Parameterize Database Queries (VULN-01): Replace string-concatenated SQL queries in login.php with MySQLi or PDO prepared statements and disable display_errors in production.

Purge Public Database Backups (VULN-02): Remove /old/mediroza_db_backup_2019.sql from the web root and store encrypted backups outside public_html.

Upgrade Cryptographic Standards (VULN-03): Migrate PDF report generation to AES-256 encryption and enforce randomly generated, high-entropy passphrases.

Disable Directory Indexing (VULN-04): Add Options -Indexes to .htaccess, restrict external access to error_log, and remove sensitive paths from robots.txt.

Disclaimer

This repository and its artifacts are published strictly for educational and portfolio documentation purposes as part of an authorized simulated security assessment lab environment (medirozahospital.com) under the Network Walks Internship Program. Sensitive personally identifiable information (PII) has been redacted from all visual evidence.
