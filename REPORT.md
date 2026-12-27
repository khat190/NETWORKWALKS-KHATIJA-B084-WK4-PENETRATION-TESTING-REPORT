# Penetration Testing Report
## Mediroza General Hospital Web Application

**Internship:** Networkwalks Cybersecurity Internship  
**Assignment:** Week 4 – Mediroza General Hospital  
**Batch:** B084  
**Assessment Type:** Controlled Black-Box Penetration Testing  
**Target:** https://medirozahospital.com  
**Operating Environment:** Kali Linux  
**Assessment Duration:** 5 Days  

---

# 1. Executive Summary

A controlled black-box penetration testing assessment was conducted against the Mediroza General Hospital web application as part of the Networkwalks Cybersecurity Internship.

The assessment focused on evaluating the security of the hospital's patient portal, identifying potential weaknesses in authentication and input validation, examining access to confidential patient reports, and investigating sensitive information exposure.

During the assessment, the following security issues were investigated:

- Information disclosure through web reconnaissance.
- Weaknesses in the patient portal's authentication and input-handling mechanisms.
- SQL injection vulnerability affecting access to patient reports.
- Exposure of encrypted patient documents.
- Weak PDF password protection.
- Exposure of sensitive employee and shareholder information through a database backup.

The assessment demonstrated that weaknesses in application security and document protection can result in unauthorised access to confidential information.

Remediation recommendations are provided to address the identified risks and improve the overall security posture of the application.

# 2. Scope and Objectives

## 2.1 Target

The authorised assessment target was:

`https://medirozahospital.com`

## 2.2 Objectives

The objectives of the assessment were:

1. Conduct initial reconnaissance against the target.
2. Examine the patient portal's authentication mechanism.
3. Identify potential SQL injection vulnerabilities.
4. Retrieve the patient reports within the authorised scope.
5. Examine PDF encryption and password protection.
6. Inspect document metadata for additional information.
7. Identify sensitive information exposed through database backups.
8. Document findings and recommend appropriate remediation.

## 2.3 Scope Restrictions

Testing was limited to the authorised target and activities defined in the assignment.

Social engineering and denial-of-service testing were excluded.

# 3. Methodology

The assessment followed a structured penetration testing approach.

| Phase | Activity |
|---|---|
| 1 | Information gathering and reconnaissance |
| 2 | Authentication testing |
| 3 | SQL injection investigation |
| 4 | Confidential document retrieval |
| 5 | PDF encryption analysis |
| 6 | Metadata inspection |
| 7 | Database exposure analysis |
| 8 | Risk assessment and reporting |

# 4. Technical Assessment and Findings

## 4.1 Web Reconnaissance

Initial reconnaissance was performed using cURL to inspect the target's robots.txt file.

The purpose was to identify publicly disclosed crawling instructions and potentially interesting application paths.

**Evidence:**

![robots.txt reconnaissance](screenshots/01-robots-txt-recon.jpeg)

**Observation:** The robots.txt file was examined as part of the initial information-gathering phase.

## 4.2 Patient Portal Authentication Testing

The patient portal authentication mechanism was examined using controlled test inputs.

Initial tests produced different responses for an unrecognised username and an incorrect password.

**Evidence:**

![Invalid username](screenshots/02-login-invalid-username.jpeg)

![Incorrect password](screenshots/03-login-invalid-password.jpeg)

**Observation:** The application returned distinguishable authentication responses.

**Security implication:** Different responses for invalid usernames and passwords may enable username enumeration, allowing an attacker to identify valid accounts.

**Recommended remediation:**
- Use generic authentication error messages.
- Implement rate limiting.
- Introduce account lockout or progressive delays.
- Monitor repeated failed login attempts.

## 4.3 SQL Injection Investigation

During input validation testing, specially crafted input produced a MySQL-related warning.

Further testing resulted in access to patient laboratory reports.

**Evidence:**

![MySQL warning](screenshots/04-sql-injection-mysql-warning.jpeg)

![Patient reports](screenshots/05-sql-injection-patient-reports.jpeg)

**Observation:** The application exhibited behaviour consistent with SQL injection, and the testing resulted in access to patient reports.

**Potential impact:**
- Unauthorised access to patient information.
- Exposure of confidential medical documents.
- Potential compromise of database confidentiality.

**Risk Rating: CRITICAL**

**Recommended remediation:**
- Replace dynamically constructed SQL queries with parameterised queries.
- Implement server-side input validation.
- Apply least-privilege database permissions.
- Avoid exposing database errors to users.
- Conduct security testing of all database-backed application inputs.

## 4.4 Patient Report Retrieval and PDF Encryption Analysis

Three patient reports were identified and retrieved during the assessment.

The documents were subsequently examined using a PDF hash extraction and password recovery workflow.

### Report 1

The PDF hash was extracted and submitted to a password recovery tool.

The recovered password was used to access the document.

**Evidence:**

![Report 1 hash](screenshots/06-report1-hash-extraction.jpeg)

![Report 1 password recovery](screenshots/07-report1-password-recovery.jpeg)

![Report 1 opened](screenshots/08-report1-decrypted-document.jpeg)

### Report 2

The same procedure was performed on the second patient report.

**Evidence:**

![Report 2 hash](screenshots/09-report2-hash-extraction.jpeg)

![Report 2 password recovery](screenshots/10-report2-password-recovery.jpeg)

![Report 2 opened](screenshots/11-report2-decrypted-document.jpeg)

### Report 3

The third report was also examined using PDF hash extraction and document inspection.

**Evidence:**

![Report 3 hash](screenshots/12-report3-hash-extraction.jpeg)

![Report 3 opened](screenshots/13-report3-document-access.jpeg)

**Observation:** The assessment identified weaknesses in the protection of the retrieved PDF documents.

**Potential impact:**
- Exposure of confidential patient information.
- Unauthorised access to medical documents.
- Increased risk of privacy violations.

**Risk Rating: HIGH**

**Recommended remediation:**
- Use strong, unique document passwords where encryption is necessary.
- Avoid relying on easily guessable passwords.
- Restrict access to patient documents through server-side authorisation.
- Avoid exposing document URLs or files to unauthorised users.
- Implement access logging and monitoring.

## 4.5 PDF Metadata Analysis

ExifTool was used to inspect the metadata of the third patient report.

The metadata was examined for document authorship and other potentially useful information.

**Evidence:**

![Report 3 metadata](screenshots/14-report3-metadata-extraction.jpeg)

**Observation:** Document metadata may disclose internal information about document creators, software and document handling.

**Security implication:** Metadata can provide useful information for further reconnaissance and may expose internal usernames or organisational details.

**Recommended remediation:**
- Remove unnecessary metadata before publishing or distributing documents.
- Establish document sanitisation procedures.
- Review files before making them publicly accessible.

## 4.6 Sensitive Database Backup Exposure

During the assessment, a database backup containing internal hospital information was identified and examined.

The backup contained two principal tables:

- `staff`
- `shareholders`

### Staff Information

The staff table contained 30 employee records, including:

- Employee names.
- Job titles.
- Departments.
- Email addresses.
- Phone numbers.
- National identification numbers.
- Monthly salary information.
- Employment joining dates.

### Shareholder Information

The shareholder table contained 10 records, including:

- Shareholder names.
- Shareholding percentages.
- Number of shares held.
- Share classifications.

**Observation:** The database backup contained sensitive employee and corporate information.

**Potential impact:**
- Employee privacy violations.
- Exposure of confidential salary information.
- Identity theft risks.
- Targeted phishing attacks.
- Disclosure of confidential corporate ownership information.

**Risk Rating: CRITICAL**

**Recommended remediation:**
- Prevent database backup files from being publicly accessible.
- Store backups outside publicly accessible web directories.
- Apply encryption to backup files.
- Restrict backup access to authorised administrators.
- Redact sensitive information when creating test or demonstration datasets.
- Monitor access to backup files and investigate unauthorised downloads.

# 5. Consolidated Risk Assessment

| ID | Finding | Severity |
|---|---|---|
| F-01 | Potential username enumeration | Medium |
| F-02 | SQL injection leading to patient report access | Critical |
| F-03 | Weak PDF password protection | High |
| F-04 | Potential information disclosure through PDF metadata | Low |
| F-05 | Exposure of confidential staff and shareholder database backup | Critical |

Risk ratings are preliminary and should be finalised based on the demonstrated exposure, exploitability and business impact.

# 6. Overall Recommendations

The following security improvements are recommended:

1. Conduct a comprehensive review of all database-backed application inputs.
2. Implement parameterised SQL queries throughout the application.
3. Strengthen authentication and account protection mechanisms.
4. Enforce server-side access controls for patient records.
5. Apply strong encryption and password management practices to confidential documents.
6. Remove unnecessary metadata from distributed documents.
7. Secure database backups and restrict access to authorised personnel.
8. Implement centralised security logging and monitoring.
9. Conduct periodic vulnerability assessments and penetration testing.
10. Establish procedures for protecting and handling sensitive employee and patient information.

# 7. Conclusion

The assessment identified multiple security weaknesses affecting the Mediroza General Hospital web application and its associated information assets.

The most significant findings involved SQL injection-related access to patient reports and exposure of confidential staff and shareholder information through a database backup.

The findings demonstrate the importance of secure input handling, strong authentication, appropriate document protection and restricted access to sensitive data.

Implementing the recommended remediation measures would significantly improve the confidentiality and security of the hospital's information systems.

# 8. Evidence Repository

Supporting screenshots and assessment evidence are available in the `screenshots/` directory of this repository.

Each screenshot is referenced in the corresponding technical finding to provide traceability between the documented observations and the assessment evidence.
