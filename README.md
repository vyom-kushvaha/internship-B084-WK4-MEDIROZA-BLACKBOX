# Mediroza General Hospital: Black-Box Web Application Penetration Testing Report

| Assessment Attribute | Details |
| :--- | :--- |
| **Client Organization** | Mediroza General Hospital |
| **Target Scope** | `https://medirozahospital.com` (Public Web Application) |
| **Engagement Type** | Black-Box Web Application Penetration Test |
| **Program Cohort** | NetworkWalks Cybersecurity Internship, Batch B084 (Week 4) |
| **Assessment Window** | 5 Days |
| **Lead Assessor** | Vyom Kushvaha |
| **Report Date** | November 29, 2026 |
| **Document Classification** | Public Sanitized Version |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Scope and Methodology](#2-scope-and-methodology)
3. [Findings and Proof of Exploitation (Milestones 1 through 4)](#3-findings-and-proof-of-exploitation-milestones-1-through-4)
4. [Risk Rating](#4-risk-rating)
5. [Recommendations and Remediation](#5-recommendations-and-remediation)
6. [Conclusion](#6-conclusion)
7. [Liability Disclaimer](#7-liability-disclaimer)
8. [Appendix: Evidence Index](#appendix-evidence-index)
9. [Author](#author)

---

## 1. Executive Summary

A five-day black-box web application penetration test was executed against the public web presence of Mediroza General Hospital (`https://medirozahospital.com`) under the NetworkWalks Batch B084 Week 4 assessment brief. The primary objective was to evaluate external security posture without prior credentials, source code, or internal architectural documentation, while demonstrating concrete business impact across four sequential project milestones.

Testing revealed a chain of severe application and server configuration weaknesses that collectively enabled full compromise of patient medical records, employee payroll data, and corporate ownership registers. Specifically, open directory listings and unauthenticated crawler directives exposed internal application paths (`/patient/`, `/staff/`, and `/old/`). Within the patient portal (`/patient/login.php`), improper SQL query construction allowed authentication bypass through a comment-based injection payload (`admin'--`), providing unauthenticated access to the laboratory report dashboard and three encrypted patient pathology reports. Offline cryptographic analysis rapidly recovered the passwords safeguarding all three PDF files because each relied on weak dictionary values or predictable keyboard symbol sequences.

In parallel, operational metadata left inside an unlocked pathology report and disallow directives in `robots.txt` pointed directly to `/old/`. That legacy path had directory indexing enabled and hosted an unauthenticated SQL database dump (`mediroza_db_backup_2019.sql`). Inspection of the backup confirmed complete records for 30 hospital employees, including national identification numbers, contact details, and monthly salaries, alongside 10 corporate shareholder records detailing equity percentages and share classes.

**Overall Risk Posture: Critical.** None of these compromises required zero-day vulnerabilities, memory corruption, or operating-system command execution. An external adversary using a standard browser and freely available command-line utilities could replicate the entire attack chain. Immediate remediation is required to purge exposed backup files, disable directory indexing, deploy parameterized SQL queries, and enforce rigorous document and session access controls.

### Milestone Completion Overview

| Milestone | Core Objective | Outcome |
| :--- | :--- | :--- |
| **Milestone 1** | Perform reconnaissance, bypass patient portal controls, and retrieve three encrypted patient lab reports | Completed |
| **Milestone 2** | Extract PDF password verifiers, crack file encryption offline, and verify report access and metadata | Completed |
| **Milestone 3** | Locate and extract exposed hospital payroll and shareholder records from the server | Completed |
| **Milestone 4** | Correlate attack paths, validate evidence governance, and deliver prioritized remediation guidance | Completed |

---

## 2. Scope and Methodology

### 2.1 Engagement Scope and Boundaries

Testing was strictly confined to the externally reachable web application at `https://medirozahospital.com` and its exposed routes discovered during black-box evaluation. No internal network segments, employee workstations, or underlying shared-hosting tenant environments outside the target domain were targeted.

The following operational guardrails governed the engagement:

* **Black-Box Starting State:** Zero user credentials, backend source files, or network diagrams were supplied prior to testing.
* **Prohibited Techniques:** Social engineering, phishing campaigns, denial-of-service floods, destructive file modification, persistent backdoors, and lateral movement into unrelated infrastructure were explicitly excluded.
* **Data Sanitization Policy:** To prevent secondary disclosure in this public repository, patient clinical values, national identification numbers, telephone numbers, email addresses, individual salary amounts, and full personal shareholding entries are omitted or redacted.

### 2.2 Assessment Methodology

The assessment followed an evidence-driven black-box methodology aligned with the OWASP Web Security Testing Guide (WSTG) and the Penetration Testing Execution Standard (PTES):

1. **Reconnaissance and Fingerprinting:** Gathering passive DNS, WHOIS, mail routing, HTTP header, CMS banner, and Web Application Firewall (WAF) telemetry to profile the attack surface.
2. **Enumeration and Route Discovery:** Reviewing `robots.txt` and `sitemap.xml`, conducting controlled directory discovery, and inspecting web server responses for exposed administrative, legacy, or operational files.
3. **Vulnerability Verification and Exploitation:** Evaluating authentication forms for input-handling flaws, error leakage, and enumeration behaviors; extracting retrieved documents; executing offline cryptographic recovery; and validating legacy data exposure.
4. **Risk Correlation and Reporting:** Connecting chained weaknesses into end-to-end attack paths, scoring business and regulatory impact, and producing phased technical remediation steps.

### 2.3 Assessment Environment and Tooling

Testing was conducted from a Kali Linux workstation supplemented by standard web inspection and cryptographic recovery tools:

| Category | Tools Used | Purpose |
| :--- | :--- | :--- |
| **DNS and Domain Profiling** | `whois`, `nslookup`, `dig`, `dnsrecon` | Identify registrar records, name servers, A/AAAA records, mail exchangers, SPF/DMARC configuration, and IP resolution |
| **Stack and WAF Fingerprinting** | `whatweb`, `wafw00f`, `curl` | Detect web server software, CMS version tags, HTTP response headers, and WAF filtering behavior |
| **Network and Web Scanning** | `nmap`, `nikto`, `gobuster`, `ffuf` | Enumerate exposed TCP ports, directory indexing issues, missing security headers, and hidden paths |
| **Web Request Analysis** | Burp Suite Community Edition, Browser DevTools | Intercept login requests, compare HTTP status codes, test SQL injection payloads, and verify session handling |
| **Hash Extraction and Cracking** | OnlineHashCrack PDF Extractor, NetworkWalks Hash Calculator, `pdf2john.pl`, NetworkWalks Password Cracker, John the Ripper, `pdfcrack` | Extract `$pdf$` password hashes and perform offline dictionary attacks against encrypted pathology reports |
| **Artifact and Metadata Review** | `exiftool`, `wget` | Retrieve exposed backup archives and extract embedded document author and comment metadata |

### 2.4 Operational Constraints

Two technical constraints shaped automated enumeration during testing:

* **WAF Filtering:** `wafw00f` and response behavior confirmed LiteSpeed WAF enforcement. Automated directory discovery required throttled request concurrency and standard browser `User-Agent` headers to avoid rate limiting.
* **Generic HTTP 200 Responses (Soft-404):** Several nonexistent routes returned HTTP `200 OK` status codes with uniform template bodies rather than HTTP `404 Not Found`. Content-length filtering was applied in `gobuster` and `ffuf` to eliminate false positives.

---

## 3. Findings and Proof of Exploitation (Milestones 1 through 4)

### 3.1 Milestone 1: Reconnaissance, Authentication Bypass, and Retrieval of Patient Reports

#### A. External Reconnaissance and Fingerprinting

Passive and active reconnaissance established the hosting and application profile of `medirozahospital.com`:

* **Domain Registration and DNS Records:** `whois` identified NameCheap as the registrar with hosting name servers `dns1.namecheaphosting.com` and `dns2.namecheaphosting.com`. Both `nslookup` and `dig` resolved `medirozahospital.com` to IPv4 `199.188.201.16` (reverse DNS `server274-1.web-hosting.com`), with `nslookup` also returning the mapped IPv6 address `64:ff9b::c7bc:c910`.
* **Mail Security Configuration:** `dnsrecon` enumerated Jellyfish MX endpoints (`mx1-hosting.jellyfish.systems` through `mx3-hosting.jellyfish.systems`), an SPF record (`~all`) referencing additional hosting IPs (`199.188.201.7` and `199.188.201.38`), and a DMARC policy set to `v=DMARC1; p=none;`, providing no active enforcement against email spoofing.
* **Web Stack and HTTP Headers:** `curl -I` confirmed HTTP/2 responses fronted by `LiteSpeed` (`server: LiteSpeed`, `x-turbo-charged-by: LiteSpeed`, `content-length: 5445`). Public HTML metadata and footer tags further disclosed **Mediroza CMS 1.4.2**, alongside standard hosting ports (`21`, `25`, `26`, `53`, `80`, `110`, `143`, `443`, `465`, `587`, `993`, `995`) and missing HTTP security headers (`Strict-Transport-Security`, `X-Content-Type-Options`, `Content-Security-Policy`, `Referrer-Policy`, and `Permissions-Policy`).
* **Crawler Policy and Sitemap Mapping:** Checking `sitemap.xml` listed standard public pages (`index.html`, `about.html`, `doctors.html`, `contact.html`), whereas `robots.txt` explicitly disallowed `/patient/`, `/staff/`, and `/old/`, exposing sensitive portal and legacy paths during initial reconnaissance.

![Mediroza General Hospital public homepage](screenshots/milestone-1-initial-access/01-homepage-recon.png)

![WHOIS lookup for medirozahospital.com](screenshots/milestone-1-initial-access/02-whois-recon.jpg)

![DNS resolution via nslookup](screenshots/milestone-1-initial-access/03-nslookup-recon.png)

![DNS A-record verification via dig](screenshots/milestone-1-initial-access/04-dig-dns-recon.jpg)

![HTTP response headers confirming LiteSpeed server](screenshots/milestone-1-initial-access/05-curl-headers-litespeed.jpg)

![robots.txt exposing restricted directories](screenshots/milestone-1-initial-access/06-robots-txt-disclosure.png)

![sitemap.xml listing public application pages](screenshots/milestone-1-initial-access/07-sitemap-xml-recon.png)

#### B. Portal Entry Points, Form Inspection, and Directory Exposure

Following discovery of `/patient/` and `/staff/` in `robots.txt` and site navigation, both authentication endpoints were inspected. Requesting `/patient/login.php` presented the Patient Portal login form, while inspecting the retrieved login markup (`login_page.html`) via `sed` and `grep` confirmed standard `POST` form submission to `login.php` with `username` and `password` fields, no hidden anti-CSRF token fields, and links pointing between `/staff/login.php`, `/patient/login.php`, and the `Mediroza CMS` footer.

Directory enumeration further showed directory indexing (CWE-548) enabled across exposed subdirectories (`/patient/`, `/staff/`, and `/old/`), revealing server scripts (`login.php`, `portal.php`, `download.php`, `logout.php`), a publicly readable `error_log` (~250 KB), and the `reports/` directory without authentication.

![Patient Portal login interface at /patient/login.php](screenshots/milestone-1-initial-access/08-patient-portal-login-page.png)

![HTML source inspection of login form confirming POST handler and missing CSRF token](screenshots/milestone-1-initial-access/09-login-html-source-analysis.jpg)

#### C. SQL Error Disclosure, Username Enumeration, and Authentication Bypass

Testing input handling on `/patient/login.php` uncovered three interrelated authentication flaws:

1. **Verbose SQL Error Disclosure:** Submitting a test tautology payload (`' OR 1=1 --`) in the `username` field triggered a raw database exception directly inside the rendered web interface:

```text
Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '' OR 1=1 --' at line 1
```

This confirmed that user-supplied input was concatenated directly into an unparameterized SQL statement.

2. **Username Enumeration:** Differential error responses distinguished invalid usernames (`Username not found`) from valid accounts paired with wrong passwords (`Incorrect password`), allowing confirmation of the `admin` account prior to exploitation.
3. **SQL Injection Authentication Bypass:** Submitting a comment-termination payload targeting the `admin` account neutralized the trailing password check in the backend `WHERE` clause:

```text
Endpoint : https://medirozahospital.com/patient/login.php
Username : admin' --
Password : [any arbitrary value, e.g., 12345]
```

*(Note: Testing confirmed comment termination via `admin' --` and `admin'--` truncated query evaluation appropriately.)* Upon submission, the server returned an HTTP `302 Found` redirect to `/patient/portal.php` accompanied by an authenticated `PHPSESSID` session cookie.

![Raw mysqli_query syntax error disclosure triggered on Patient Portal login](screenshots/milestone-1-initial-access/10-sqli-error-disclosure.png)

![SQL injection authentication bypass payload submitted at patient login](screenshots/milestone-1-initial-access/11-sqli-auth-bypass-login.png)

#### D. Retrieval of Confidential Patient Lab Reports

Accessing `/patient/portal.php` ("My lab reports") under the bypassed session displayed three downloadable, password-encrypted pathology reports linked to sequential laboratory reference identifiers, without per-patient authorization enforcement:

| Report Filename | Patient Reference | Lab Reference | Report Date | Protection Status |
| :--- | :--- | :--- | :--- | :--- |
| `patient_report_1.pdf` | S. Dlamini | `LR-2024-1187` | 2024-11-04 | Password-encrypted PDF |
| `patient_report_2.pdf` | P. Reddy | `LR-2024-1192` | 2024-11-05 | Password-encrypted PDF |
| `Pathology Report - E. Thompson.pdf` (`patient_report_3.pdf`) | E. Thompson | `LR-2024-1205` | 2024-11-06 | Password-encrypted PDF |

All three files were downloaded locally for offline cryptographic analysis, fulfilling Milestone 1.

![Authenticated patient portal listing three encrypted pathology reports](screenshots/milestone-1-initial-access/12-authenticated-portal-reports.png)

---

### 3.2 Milestone 2: Offline Cryptographic Cracking and Metadata Analysis

#### A. PDF Hash Extraction and Parser Compatibility

Opening any of the three retrieved PDFs triggered a document-open password prompt (`MD5-RC4 / SHA2-AES 128-bit`). To recover the plaintext reports offline, `$pdf$2*3*128*4294967292*...` password verifiers were extracted for all three files (`patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`) using **OnlineHashCrack** (`pdf2john` / `pdf2hashcat` format), alongside local verification via **`pdf2john.pl`** and **NetworkWalks Hash Calculator**.

When testing extracted hashes in John the Ripper on Kali Linux, raw `pdf2john` strings containing the unsigned 32-bit permission integer `4294967292` can cause John to report `No password hashes loaded`. Normalizing that single permission integer to its signed 32-bit equivalent (`-4`) allows John to load the hashes cleanly as `PDF [MD5 SHA2 RC4/AES 32/64]` without altering any encrypted payload bytes:

```bash
pdf2john.pl patient_report_3.pdf > report3.hash
sed -i 's/\*4294967292\*/\*-4\*/' report3.hash
john --format=PDF --wordlist=/usr/share/wordlists/rockyou.txt report3.hash
john --show --format=PDF report3.hash
```

![Password prompt displayed when opening patient_report_1.pdf](screenshots/milestone-2-pdf-cracking/01-pdf-password-prompt.png)

![Extracted PDF hash for patient_report_1.pdf](screenshots/milestone-2-pdf-cracking/02-pdf1-hash-extraction.png)

![Extracted PDF hash for patient_report_2.pdf](screenshots/milestone-2-pdf-cracking/03-pdf2-hash-extraction.png)

![Extracted PDF hash for patient_report_3.pdf](screenshots/milestone-2-pdf-cracking/04-pdf3-hash-extraction.png)

#### B. Dictionary Attack Execution and Verification

Using the **NetworkWalks Password Cracker** (built-in 100-entry wordlist) alongside **John the Ripper** / **`pdfcrack`**, all three PDF passwords were recovered against standard dictionaries:

| Target Document | Patient Reference | Recovery Tool & Wordlist | Recovered Password | Observations |
| :--- | :--- | :--- | :--- | :--- |
| `patient_report_1.pdf` | Sipho Dlamini (`MG-P-10231`) | NetworkWalks Password Cracker (built-in 100-entry list) | `123456` | Cracked on attempt 1/100 (< 1 second) |
| `patient_report_2.pdf` | Priya Reddy (`MG-P-10244`) | NetworkWalks Password Cracker (built-in 100-entry list) | `password` | Cracked on attempt 2/100 (< 1 second) |
| `patient_report_3.pdf` | Emily Thompson (`MG-P-10258`) | John the Ripper / `pdfcrack` (`password.lst` / `rockyou.txt`) | `!@#$%^&` | Predictable top-row keyboard shift pattern; cracked via dictionary pass |

Entering each recovered password unlocked the corresponding document, exposing comprehensive Protected Health Information (PHI) spanning full patient names, medical record identifiers, birth dates, attending physicians, specimen details, and pathology laboratory results. To protect sensitive clinical and identity fields in this public repository, patient identifiers, dates of birth, and diagnostic result values are blurred in the unlocked document captures below and omitted from textual summaries.

![Dictionary attack recovering 123456 for patient_report_1.pdf](screenshots/milestone-2-pdf-cracking/05-pdf1-cracked-123456.jpg)

![Dictionary attack recovering password for patient_report_2.pdf](screenshots/milestone-2-pdf-cracking/06-pdf2-cracked-password.jpg)

![Unlocked pathology laboratory report for Sipho Dlamini (patient ID, DOB, and clinical values blurred)](screenshots/milestone-2-pdf-cracking/08-unlocked-report-1-dlamini.png)

![Unlocked pathology laboratory report for Priya Reddy (patient ID, DOB, and clinical values blurred)](screenshots/milestone-2-pdf-cracking/09-unlocked-report-2-reddy.png)

![Unlocked pathology laboratory report for Emily Thompson (patient ID, DOB, and clinical values blurred)](screenshots/milestone-2-pdf-cracking/10-unlocked-report-3-thompson.png)

#### C. Operational Path Disclosure via PDF Metadata

Inspecting the unlocked `patient_report_3.pdf` with `exiftool` revealed internal authoring metadata left embedded by the hospital's CMS export module (`Mediroza CMS 1.4.2`, matching the document footer):

```text
Author   : j.malik
Creator  : Mediroza CMS 1.4.2
Comments : DB backup moved to /old before site migration, do not delete.
```

Embedding internal administrative remarks inside patient-distributed files directly leaked an operational backup path (`/old`) on the production web server, completing Milestone 2 and creating a direct pivot into Milestone 3.

---

### 3.3 Milestone 3: Discovery and Extraction of Exposed Legacy Database Backup

#### A. Path Discovery via `robots.txt`, Automated Scanning, and Metadata Correlation

Two independent reconnaissance signals converged on the same hidden server path:

1. **Crawler Directives (`robots.txt`):** Requesting `https://medirozahospital.com/robots.txt` revealed three `Disallow` rules intended to hide sensitive folders from search engines rather than enforce server-side authentication:

```text
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap: https://medirozahospital.com/sitemap.xml
```

2. **PDF Metadata Hint:** The administrative comment extracted in Milestone 2 explicitly confirmed that a database backup had been relocated to `/old`.

Both Burp Suite Repeater (`GET /robots.txt HTTP/2` returning `HTTP/2 200 OK` via `LiteSpeed`) and direct browser navigation confirmed that `/old/` had directory indexing enabled without authentication, exposing the SQL backup file `mediroza_db_backup_2019.sql` (6,346 bytes, HTTP `200 OK`, `content-type: text/x-sql`).

![Close-up of robots.txt listing /patient/, /staff/, and /old/ paths](screenshots/milestone-3-data-exposure/01-robots-txt-closeup.png)

![Burp Suite Repeater confirming HTTP/2 200 OK response for /robots.txt](screenshots/milestone-3-data-exposure/01b-burp-repeater-robots-txt.png)

#### B. Exposure Analysis: Staff Payroll and Shareholder Registers

Retrieving `https://medirozahospital.com/old/mediroza_db_backup_2019.sql` directly in the browser (and via `wget`) without credentials yielded a full schema and data dump of database `mediroza_hr`, generated by the `Mediroza CMS 1.4.2` backup utility. Its file header carried an explicit internal confidentiality notice (`WARNING: contains confidential staff and shareholder records`) and contained `CREATE TABLE` and `INSERT INTO` statements for two tables:

1. **`staff` Table (30 Employee Records):**
   * **Exposed Schema Fields:** `id`, `full_name`, `job_title`, `department`, `email`, `phone`, `national_id`, `monthly_salary_zar`, `date_joined`.
   * **Scope of Compromise:** Covered every organizational tier from executive leadership (Medical Director, Chief Financial Officer, Chief Pathologist, HR Director) to clinical specialists, nursing staff, pharmacy, radiology, diagnostics laboratory, IT (including `j.malik`, matching the PDF metadata author), facilities, security, and front-office administration.

2. **`shareholders` Table (10 Shareholder Records):**
   * **Exposed Schema Fields:** `id`, `shareholder_name`, `share_percent`, `shares_held`, `share_class` (`Ordinary` and `Preferential`).
   * **Scope of Compromise:** Disclosed internal physician/executive equity stakes alongside external holding companies and family trusts.

| Exposed Data Asset | Record Count | Sensitive Field Categories Confirmed | Public Handling |
| :--- | :--- | :--- | :--- |
| `staff` table (`mediroza_hr`) | 30 | Full names, titles, departments, emails, phone numbers, national IDs, monthly ZAR salaries, hire dates | Individual records, IDs, contacts, and salary amounts omitted and blurred in evidence |
| `shareholders` table (`mediroza_hr`) | 10 | Shareholder names, ownership percentages, share counts, share classes | Individual shareholder identities and equity figures omitted |

This verified unauthorized access to both hospital employee payroll data and shareholder ownership records, completing Milestone 3.

![Exposed SQL backup header and staff table schema at /old/mediroza_db_backup_2019.sql with employee data rows blurred](screenshots/milestone-3-data-exposure/03-sql-backup-staff-schema-redacted.jpg)

---

### 3.4 Milestone 4: Attack-Chain Correlation, Secondary Findings, and Evidence Governance

#### A. End-to-End Chained Attack Path

Milestone 4 consolidated the technical findings into an auditable risk narrative and verified evidence package. Rather than isolated misconfigurations, the assessment demonstrated two converging attack chains that escalated ordinary web requests into comprehensive data compromise:

```text
Chain A: Patient Health Record Compromise
  Public Recon & Directory Indexing (/patient/)
        |
        v
  Login Enumeration & Verbose mysqli_query() Error Disclosure
        |
        v
  SQL Injection Authentication Bypass (admin'-- -> HTTP 302)
        |
        v
  Unrestricted Portal Listing & Predictable Report Retrieval (3 PDFs)
        |
        v
  Offline Dictionary Recovery (123456, password, !@#$%^&) -> Full PHI Access
        |
        +---> PDF Metadata Comment ("DB backup moved to /old")
                    |
Chain B: Corporate Payroll & Ownership Compromise       v
  robots.txt Disallow (/old/) ---> Public Directory Listing (/old/)
                                          |
                                          v
                            Unauthenticated Download of .sql Dump
                                          |
                                          v
                            30 Staff Salaries/National IDs + 10 Shareholders
```

#### B. Supporting Attack-Surface Weaknesses

Beyond the primary exploitation chain, Milestone 4 documented five secondary security hygiene gaps affecting overall resilience:

1. **Missing HTTP Security Headers:** Absence of `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy` increases exposure to downgrade, MIME-sniffing, and cross-site framing threats.
2. **Public Error Log Exposure:** `/patient/error_log` (~250 KB) was directly downloadable from the `/patient/` directory index, creating an ongoing vector for server path and runtime stack disclosure.
3. **CMS and Server Version Leakage:** HTML metadata (`Mediroza CMS 1.4.2`) and server response headers (`LiteSpeed`, `PHP/8.2.33`) simplify targeted exploit selection.
4. **Unenforced DMARC Policy (`p=none`):** Email spoofing against `medirozahospital.com` is neither quarantined nor rejected, heightening phishing risk against patients and staff.
5. **Soft-404 Generic Responses:** Returning HTTP `200` for nonexistent endpoints reduces security monitoring clarity and masks legitimate 404 telemetry.

#### C. Evidence Governance and Public Redaction Controls

To preserve evidentiary integrity without triggering secondary data leaks:

* Every finding in Milestones 1 through 3 was independently reproduced and mapped to timestamped terminal or browser artifacts.
* Clinical diagnostic outputs, patient dates of birth, raw staff national IDs, phone numbers, email addresses, individual salary figures, and complete shareholding tables are withheld from this public repository. Where applicable, sensitive fields visible in uploaded screenshots have been blurred prior to inclusion.

---

## 4. Risk Rating

Risk ratings were assigned using a qualitative **Likelihood x Impact** methodology aligned with healthcare data sensitivity and regulatory exposure (including national privacy mandates such as POPIA and HIPAA-equivalent safeguards for Protected Health Information and national identity numbers).

* **Critical:** Trivial or unauthenticated exploitation causing systemic compromise of sensitive medical, personal, or corporate data.
* **High:** Straightforward exploitation or weak defense-in-depth directly enabling unauthorized access to protected records or internal system structure.
* **Medium:** Significant misconfiguration or information disclosure that accelerates targeted attacks or undermines defensive isolation.
* **Low:** Minor defensive gap or informational weakness with limited standalone impact.

### Consolidated Vulnerability and Risk Register

| ID | Finding | Affected Asset | Likelihood | Impact | Overall Risk | Business & Technical Justification |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **F01** | Unauthenticated Legacy Database Backup Exposure | `/old/mediroza_db_backup_2019.sql` | High | Critical | **Critical** | Direct download with zero authentication exposes 30 staff national IDs, contacts, and salaries plus 10 shareholder equity records. |
| **F02** | SQL Injection Authentication Bypass | `/patient/login.php` | High | Critical | **Critical** | Unsanitized query concatenation lets any remote actor bypass authentication via `admin'--` and access patient records. |
| **F03** | Broken Object-Level Report Access Controls | `/patient/portal.php`, `/patient/download.php` | High | High | **High** | Authenticated session grants access to multiple distinct patients' pathology files with sequential identifiers and no ownership checks. |
| **F04** | Weak Encryption Passwords on Patient PDFs | Retrieved Pathology PDFs (`patient_report_1..3.pdf`) | High | High | **High** | Trivial dictionary passwords (`123456`, `password`, `!@#$%^&`) fail within seconds offline, neutralizing file-level encryption. |
| **F05** | Directory Indexing Enabled on Web Directories | `/patient/`, `/staff/`, `/old/` | High | High | **High** | Exposes internal script layout, operational logs (`error_log`), and legacy database archives without brute-force guessing. |
| **F06** | Verbose SQL Error Disclosure and Username Enumeration | `/patient/login.php` | High | Medium | **Medium** | Raw `mysqli_query()` errors reveal SQL syntax and engine type; distinct failure messages confirm valid usernames. |
| **F07** | Sensitive Operational Metadata in PDFs and `robots.txt` Reliance | `patient_report_3.pdf`, `/robots.txt` | Medium | Medium | **Medium** | Internal CMS comment (`j.malik`) and `Disallow` rules explicitly pinpoint restricted directories (`/old/`, `/staff/`, `/patient/`). |
| **F08** | Publicly Readable Server `error_log` and Missing Security Headers | `/patient/error_log`, HTTP Responses | Medium | Medium | **Medium** | Exposed log file aids reconnaissance; missing HSTS, CSP, and `X-Content-Type-Options` weaken browser-side protections. |
| **F09** | Unenforced DMARC (`p=none`), Version Banners, and Soft-404 Handling | DNS TXT, HTTP Headers, CMS Meta Tags | Low | Low | **Low** | Increases domain spoofing exposure and facilitates technology profiling (`Mediroza CMS 1.4.2`) without immediate data access. |

---

## 5. Recommendations and Remediation

Remediation actions are prioritized into four execution horizons to eliminate immediate exposure first and establish sustainable application security controls.

### 5.1 Immediate Containment (0 to 24 Hours)

1. **Purge Exposed Legacy Backups (F01):** Delete `/old/` and `mediroza_db_backup_2019.sql` from the public web root immediately, purge any upstream proxy or CDN caches, and audit all directories for `.sql`, `.bak`, `.tar.gz`, or `.zip` archives. Relocate backups exclusively to encrypted off-root storage inaccessible over HTTP/HTTPS.
2. **Disable Directory Indexing Globally (F05):** Turn off automatic directory listings across LiteSpeed/Apache (`Options -Indexes` or server-wide `autoindex off`) and block public HTTP retrieval of `error_log` files (F08).
3. **Contain Compromised Credentials and Initiate Breach Assessment (F01, F02):** Invalidate all active `PHPSESSID` sessions, force password resets for portal and administrative accounts (`admin`, `j.malik`, and any accounts derived from staff records), preserve web access logs for forensic triage, and initiate statutory privacy breach notifications for exposed national IDs and patient records.

### 5.2 Short-Term Remediation (1 to 7 Days)

4. **Eliminate SQL Injection with Parameterized Queries (F02, F06):** Refactor `/patient/login.php`, `/staff/login.php`, and all database queries to use prepared statements with bound parameters (`mysqli_prepare` or PDO). Never concatenate user input into SQL strings, and bind the web application database account to least-privilege permissions.
5. **Standardize Authentication Handling and Add Rate Limiting (F06):** Return a single uniform authentication error message (`Invalid username or password`), normalize HTTP status codes and response timings, and implement exponential backoff or CAPTCHA/rate-limiting on repeated failed login attempts.
6. **Enforce Per-Patient Report Authorization (F03):** Verify session ownership server-side inside `download.php` before serving any document so a session can retrieve only reports belonging to the authenticated patient ID. Store PDF files outside the web root and replace sequential lab references with non-guessable UUIDs or signed ephemeral tokens.
7. **Suppress Production Error Output (F06):** Disable PHP `display_errors` in production and route detailed database exceptions solely to protected server-side logs.

### 5.3 Medium-Term Hardening (8 to 30 Days)

8. **Strengthen Patient Document Protection (F04):** Prefer authenticated portal delivery over shared or weak static PDF passwords. Where file encryption remains required, generate high-entropy random passphrases (minimum 14 characters) per document and deliver them via an independent out-of-band channel (e.g., verified SMS or one-time link).
9. **Sanitize PDF Export Metadata and Remove `robots.txt` Hints (F07):** Configure the `Mediroza CMS` document pipeline to strip `Author`, `Creator`, and `Comments` metadata fields prior to patient publication. Remove sensitive directory names from `robots.txt` and enforce server-level access controls instead.
10. **Deploy HTTP Security Headers and Correct Error Status Codes (F08, F09):** Configure `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy`, `Referrer-Policy`, and `Permissions-Policy`. Configure missing routes to emit true HTTP `404` responses rather than soft-404 HTTP `200` pages.
11. **Harden Email Authentication and Minimize Version Leakage (F09):** Transition DMARC from `p=none` to `p=quarantine` and then `p=reject`, review SPF IP authorizations, and strip `Mediroza CMS 1.4.2` meta generator tags and verbose `X-Powered-By` / `Server` banners.

### 5.4 Ongoing Governance and Verification

12. **Prevent Deployment Regressions:** Add automated CI/CD or pre-deployment checks that fail builds if database dumps, backup directories, or log files reside under the public web root.
13. **Periodic Re-Testing and Monitoring:** Establish centralized alerting on spikes in HTTP `302` login redirects, SQL syntax strings in logs, and anomalous report download volumes, followed by formal re-testing after remediation completes.

---

## 6. Conclusion

All four assessment milestones were completed within the authorized five-day black-box engagement window. The findings illustrate how seemingly routine operational oversights, including unparameterized login queries, enabled directory listings, predictable PDF passphrases, embedded document metadata, and forgotten database backups, reinforce one another to cause complete compromise of healthcare confidentiality and corporate privacy.

Even with a LiteSpeed WAF deployed in front of the application, fundamental server-side input validation and access-control gaps left patient pathology reports, employee national identifiers, payroll figures, and shareholder equity records exposed to unauthenticated retrieval. Executing the phased remediation roadmap in Section 5 will address these vulnerabilities at their architectural root causes and substantially strengthen Mediroza General Hospital's external security posture.

---

## 7. Liability Disclaimer

This penetration testing report documents the technical findings observed during an authorized five-day black-box security assessment of `https://medirozahospital.com` conducted under the NetworkWalks Cybersecurity Internship program (Batch B084, Week 4). All testing activities were performed strictly within the written scope and engagement boundaries defined for the target domain, without denial-of-service attempts, destructive modifications, persistence mechanisms, or probing of out-of-scope systems.

Security assessments reflect application and infrastructure posture strictly at the point in time when testing occurred. The absence of reported vulnerabilities in untested endpoints or future software updates does not constitute a warranty or guarantee against undiscovered security flaws. Neither the assessor nor affiliated program sponsors assume liability for operational disruptions, regulatory penalties, financial losses, or third-party damages arising from delayed remediation or unauthorized application of the technical details summarized in this document. Sensitive clinical values, credentials, national identifiers, contact details, salary figures, and individual ownership records encountered during verification have been sanitized or omitted from this public version.

---

## Appendix: Evidence Index

All evidence screenshots are stored under the `screenshots/` directory, organized by milestone. Uploaded and redacted files are listed below.

| Milestone | File Path | Status | Description |
| :--- | :--- | :--- | :--- |
| **Milestone 1** | `screenshots/milestone-1-initial-access/01-homepage-recon.png` | Uploaded | Mediroza General Hospital public homepage |
| **Milestone 1** | `screenshots/milestone-1-initial-access/02-whois-recon.jpg` | Uploaded | WHOIS domain registration lookup (`NameCheap, Inc.`) |
| **Milestone 1** | `screenshots/milestone-1-initial-access/03-nslookup-recon.png` | Uploaded | DNS resolution via `nslookup` (`199.188.201.16`) |
| **Milestone 1** | `screenshots/milestone-1-initial-access/04-dig-dns-recon.jpg` | Uploaded | DNS A-record lookup via `dig` |
| **Milestone 1** | `screenshots/milestone-1-initial-access/05-curl-headers-litespeed.jpg` | Uploaded | HTTP/2 response headers confirming `LiteSpeed` server |
| **Milestone 1** | `screenshots/milestone-1-initial-access/06-robots-txt-disclosure.png` | Uploaded | `robots.txt` revealing `/patient/`, `/staff/`, and `/old/` |
| **Milestone 1** | `screenshots/milestone-1-initial-access/07-sitemap-xml-recon.png` | Uploaded | `sitemap.xml` listing public URLs |
| **Milestone 1** | `screenshots/milestone-1-initial-access/08-patient-portal-login-page.png` | Uploaded | Patient Portal login form (`/patient/login.php`) |
| **Milestone 1** | `screenshots/milestone-1-initial-access/09-login-html-source-analysis.jpg` | Uploaded | HTML source review of login form (`POST` action, no CSRF token) |
| **Milestone 1** | `screenshots/milestone-1-initial-access/10-sqli-error-disclosure.png` | Uploaded | Raw `mysqli_query()` syntax warning triggered by `' OR 1=1 --` |
| **Milestone 1** | `screenshots/milestone-1-initial-access/11-sqli-auth-bypass-login.png` | Uploaded | Authentication bypass payload (`admin' --`) submitted on login page |
| **Milestone 1** | `screenshots/milestone-1-initial-access/12-authenticated-portal-reports.png` | Uploaded | Authenticated "My lab reports" portal showing three PDF reports |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/01-pdf-password-prompt.png` | Uploaded | Password prompt displayed for `patient_report_1.pdf` |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/02-pdf1-hash-extraction.png` | Uploaded | Extracted `$pdf$` hash for `patient_report_1.pdf` |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/03-pdf2-hash-extraction.png` | Uploaded | Extracted `$pdf$` hash for `patient_report_2.pdf` |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/04-pdf3-hash-extraction.png` | Uploaded | Extracted `$pdf$` hash for `patient_report_3.pdf` |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/05-pdf1-cracked-123456.jpg` | Uploaded | Dictionary attack recovering `123456` for Report 1 |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/06-pdf2-cracked-password.jpg` | Uploaded | Dictionary attack recovering `password` for Report 2 |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/08-unlocked-report-1-dlamini.png` | Uploaded (Redacted) | Unlocked Pathology Laboratory Report for Sipho Dlamini |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/09-unlocked-report-2-reddy.png` | Uploaded (Redacted) | Unlocked Pathology Laboratory Report for Priya Reddy |
| **Milestone 2** | `screenshots/milestone-2-pdf-cracking/10-unlocked-report-3-thompson.png` | Uploaded (Redacted) | Unlocked Pathology Laboratory Report for Emily Thompson |
| **Milestone 3** | `screenshots/milestone-3-data-exposure/01-robots-txt-closeup.png` | Uploaded | Close-up of `robots.txt` revealing `/patient/`, `/staff/`, and `/old/` |
| **Milestone 3** | `screenshots/milestone-3-data-exposure/01b-burp-repeater-robots-txt.png` | Uploaded | Burp Suite Repeater `GET /robots.txt` HTTP/2 response |
| **Milestone 3** | `screenshots/milestone-3-data-exposure/02-old-directory-listing.png` | Pending | Public directory listing at `/old/` exposing `mediroza_db_backup_2019.sql` |
| **Milestone 3** | `screenshots/milestone-3-data-exposure/03-sql-backup-staff-schema-redacted.jpg` | Uploaded (Redacted) | SQL backup header and `staff` table schema (data rows blurred) |
| **Milestone 4** | `screenshots/milestone-4-reporting-and-hardening/01-attack-chain-and-evidence-summary.png` | Not included | Consolidated attack chain summary |

---

## Author

* **Name:** Vyom Kushvaha
* **Role:** Cybersecurity Intern, NetworkWalks (Batch B084, Week 4)
* **GitHub:** https://github.com/vyom-kushvaha
