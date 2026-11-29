# Screenshots Directory Guide

Upload remaining captured evidence screenshots into the corresponding milestone subdirectories using the exact filenames below so all image links in the root `README.md` render automatically. Before committing, redact personal contact details, national identification numbers, clinical diagnostic values, and raw payroll figures where appropriate.

## Milestone 1: Initial Access (`screenshots/milestone-1-initial-access/`) - Uploaded

- `01-homepage-recon.png` : Mediroza General Hospital public homepage.
- `02-whois-recon.jpg` : WHOIS domain registration lookup (`NameCheap, Inc.`).
- `03-nslookup-recon.png` : DNS resolution via `nslookup` (`199.188.201.16` and IPv6).
- `04-dig-dns-recon.jpg` : DNS A-record lookup via `dig`.
- `05-curl-headers-litespeed.jpg` : HTTP/2 response headers confirming `LiteSpeed` server.
- `06-robots-txt-disclosure.png` : Contents of `robots.txt` showing `/patient/`, `/staff/`, and `/old/`.
- `07-sitemap-xml-recon.png` : Contents of `sitemap.xml`.
- `08-patient-portal-login-page.png` : Patient Portal login page (`/patient/login.php`).
- `09-login-html-source-analysis.jpg` : HTML source inspection of `login_page.html` (`POST` action, missing CSRF token).
- `10-sqli-error-disclosure.png` : Raw `mysqli_query()` syntax warning triggered by `' OR 1=1 --`.
- `11-sqli-auth-bypass-login.png` : Authentication bypass payload (`admin' --`) entered on login page.
- `12-authenticated-portal-reports.png` : Authenticated "My lab reports" portal showing three encrypted pathology reports.

## Milestone 2: PDF Cracking (`screenshots/milestone-2-pdf-cracking/`) - Partially Uploaded

- `01-pdf-password-prompt.png` : Uploaded - Password prompt displayed for `patient_report_1.pdf`.
- `02-pdf1-hash-extraction.png` : Uploaded - Extracted `$pdf$` hash for `patient_report_1.pdf`.
- `03-pdf2-hash-extraction.png` : Uploaded - Extracted `$pdf$` hash for `patient_report_2.pdf`.
- `04-pdf3-hash-extraction.png` : Uploaded - Extracted `$pdf$` hash for `patient_report_3.pdf`.
- `05-pdf1-cracked-123456.jpg` : Uploaded - Dictionary attack recovering `123456` for Report 1.
- `06-pdf2-cracked-password.jpg` : Uploaded - Dictionary attack recovering `password` for Report 2.
- `07-pdf3-cracked.png` : Pending - Offline password recovery output for Report 3 (`!@#$%^&`).
- `08-unlocked-report-1-dlamini.png` : Uploaded (Redacted) - Unlocked Pathology Laboratory Report for Sipho Dlamini (ID, DOB, results blurred).
- `09-unlocked-report-2-reddy.png` : Uploaded (Redacted) - Unlocked Pathology Laboratory Report for Priya Reddy (ID, DOB, results blurred).
- `10-unlocked-report-3-thompson.png` : Uploaded (Redacted) - Unlocked Pathology Laboratory Report for Emily Thompson (ID, DOB, results blurred).
- `11-pdf-metadata-exiftool.png` : Pending - ExifTool metadata output showing the internal `/old` comment.

## Milestone 3: Data Exposure (`screenshots/milestone-3-data-exposure/`) - Partially Uploaded

- `01-robots-txt-closeup.png` : Uploaded - Close-up of `robots.txt` showing disallowed paths.
- `01b-burp-repeater-robots-txt.png` : Uploaded - Burp Suite Repeater `GET /robots.txt` response (`HTTP/2 200 OK`).
- `02-old-directory-listing.png` : Pending - Public directory index at `/old/` listing the SQL backup file.
- `03-sql-backup-staff-schema-redacted.jpg` : Uploaded (Redacted) - SQL backup header and `staff` table schema with employee rows blurred.
- `04-sql-backup-shareholders-redacted.png` : Pending - SQL backup `shareholders` table structure confirmation (individual values masked).

## Milestone 4: Reporting and Hardening (`screenshots/milestone-4-reporting-and-hardening/`) - Pending

- `01-attack-chain-and-evidence-summary.png` : Consolidated attack chain diagram or final verification evidence overview.
