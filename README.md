# 🛡️ Mediroza General Hospital — Black-Box Penetration Test

> NetworkWalks Week 4 Project · Black-box web application penetration test
> **Status:** Draft pending final evidence review

[![Assessment Type](https://img.shields.io/badge/assessment-black--box-blueviolet)]()
[![Severity](https://img.shields.io/badge/highest%20severity-critical-red)]()
[![Status](https://img.shields.io/badge/status-draft-yellow)]()

## 📋 Overview

This repository documents a black-box security assessment performed against
`medirozahospital.com` as part of a cybersecurity training project. The engagement
covered passive reconnaissance, web technology fingerprinting, public resource
discovery, and document/metadata analysis.

| | |
|---|---|
| **Target** | `https://medirozahospital.com` |
| **Assessment type** | Black-box penetration test |
| **Assessment period** | 5 days |
| **Analyst** | Rey |
| **Framework** | NetworkWalks Week 4 Project |

## 🔎 Key Findings

| # | Finding | Severity |
|---|---|---|
| 1 | Publicly accessible database backup (`/old/mediroza_db_backup_2019.sql`) | 🔴 Critical |
| 2 | PDF metadata disclosure (leaked path to the exposed backup) | 🟠 Medium |
| 3 | Publicly accessible, encrypted patient report documents | 🟠 High (pending full validation) |

**Impact summary:** An unauthenticated directory listing exposed a MySQL backup
containing 30 employee records (names, national IDs, salaries, contact details)
and 10 shareholder ownership records. Metadata in a recovered patient PDF
referenced the same exposed directory, and three encrypted patient lab reports
were also publicly retrievable — one of which was successfully decrypted during
the assessment.

Full technical detail, evidence, and remediation guidance are in the
[final report](reports/Mediroza-Penetration-Test-Report.pdf).

## 📁 Repository Structure

```
.
├── reports/
│   ├── Mediroza-Penetration-Test-Report.pdf   # Full written report
│   └── M3-Analysis.txt                        # Milestone 3 data extraction & analysis notes
│
└── evidence/
    ├── screenshots/        # Chronological terminal & browser evidence (14 images)
    ├── database/           # Recovered SQL backup (see ⚠️ Handling Sensitive Evidence)
    └── patient-reports/    # (placeholder — add recovered patient PDFs here if sharing)
```

## 🧪 Methodology

- Passive reconnaissance and DNS enumeration
- Web technology identification (`WhatWeb`, `theHarvester`)
- HTTP header and `robots.txt` inspection
- Sitemap and publicly accessible resource analysis
- Patient portal and document investigation
- PDF encryption and metadata analysis (`pdfinfo`, `qpdf`, `pdfcrack`, `john`)
- Database backup examination

No denial-of-service testing or social engineering was conducted.

## 🖥️ Evidence Walkthrough

| Step | Screenshot | Description |
|---|---|---|
| 1 | `01-whatweb-recon.png` | `WhatWeb` fingerprint of target (LiteSpeed, HTTP 403) |
| 2 | `02-theharvester-recon.png` | `theHarvester` OSINT sweep |
| 3 | `03-patient-login-source.png` | Patient portal login page source, CMS version disclosed |
| 4 | `04-patient-login-form-grep.png` | Login form fields isolated via `grep` |
| 5 | `05-patient-reports-found.png` | Three patient report PDFs discovered |
| 6 | `06-pdf-file-stats.png` | File stat metadata for recovered PDFs |
| 7 | `07-pdf-encryption-check.png` | `pdfinfo` / `qpdf` encryption analysis |
| 8–9 | `08/09-patient-report-1-view*.png` | Decrypted report (unencrypted) opened |
| 10 | `10-pdf-password-prompt.png` | Password prompt on encrypted report 2 |
| 11 | `11-patient-report-2-view.png` | Report 2 opened after credential entry |
| 12 | `12-patient-report-3-view.png` | Report 3 preview |
| 13–14 | `13/14-pdfcrack*.png` | `pdfcrack` recovering report 3's user password |

## ⚠️ Handling Sensitive Evidence

The recovered SQL backup and patient documents contain **personally identifiable
information** (names, national ID numbers, salaries, patient records). Even in a
training/lab context, publishing this verbatim on a public GitHub repo repeats
the exact exposure this assessment flags as Finding 1.

Before pushing this repo **publicly**, consider:
- Keeping the repository **private**, or
- Redacting/replacing real-looking identifiers (national IDs, emails, phone
  numbers, patient names) with placeholders in a sanitized copy, or
- Removing `evidence/database/` and the patient report evidence from the public
  copy and only referencing them by hash/description in the report.

## 🔧 Remediation Priorities

1. Immediately remove the exposed SQL backup from public access
2. Disable directory listing across the web server
3. Move backups outside the public web root
4. Review access logs for possible unauthorized downloads
5. Secure patient documents behind authentication and authorization
6. Sanitize PDF metadata before distribution
7. Audit backup handling, retention, and access-control procedures
8. Rotate any credentials exposed in the backup

## 📄 License / Disclaimer

This assessment was conducted for educational purposes under an authorized
training scope. All findings are documented for learning and portfolio purposes
only. See [`DISCLAIMER.md`](DISCLAIMER.md).
