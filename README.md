# Mediroza General Hospital – Penetration Testing Assessment

## Project Overview

This repository documents a controlled black-box penetration testing assessment of the Mediroza General Hospital web application, conducted as part of the Networkwalks Cybersecurity Internship – Week 4.

The assessment focused on identifying security weaknesses in the hospital's web application, evaluating authentication mechanisms, examining potential SQL injection vulnerabilities, recovering access to encrypted patient reports, and identifying sensitive information exposure.

## Assessment Objectives

- Perform initial reconnaissance of the target application.
- Evaluate the security of the patient portal authentication mechanism.
- Identify and validate potential SQL injection vulnerabilities.
- Retrieve and examine confidential patient reports within the authorised assessment scope.
- Analyse PDF encryption and recover document access credentials.
- Inspect document metadata and investigate exposed information.
- Identify sensitive staff and shareholder information in an exposed database backup.
- Recommend appropriate security controls and remediation measures.

## Scope

**Target:** `https://medirozahospital.com`

Testing was conducted within the scope and restrictions specified in the Networkwalks Week 4 assignment.

## Tools and Technologies

- Kali Linux
- cURL
- Web Browser
- John the Ripper
- PDF Hash Calculator
- PDF Password Recovery Tool
- qpdf
- ExifTool

## Repository Structure

| Directory/File | Description |
|---|---|
| `REPORT.md` | Detailed penetration testing report |
| `screenshots/` | Screenshots documenting assessment activities and findings |
| `findings/` | Supporting finding documentation |

## Key Areas Investigated

1. Web reconnaissance
2. Authentication testing
3. SQL injection assessment
4. PDF encryption analysis
5. Metadata inspection
6. Sensitive database information exposure

## Evidence

Screenshots are referenced directly within `REPORT.md` to maintain traceability between the documented findings and the assessment evidence.

## Disclaimer

This repository documents an authorised cybersecurity training assessment conducted under the scope defined by the internship assignment.

Sensitive personal information, including national identification numbers, personal contact details and confidential records, should be redacted from publicly accessible evidence.

No confidential patient records or unredacted database backups are intentionally published in this repository.
