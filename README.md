
# NetworkWalks Week 4 – Web Application Penetration Testing

## Project Overview
This project was completed as part of the NetworkWalks Cybersecurity Internship.

The assessment involved an authorized black-box penetration test of the Mediroza General Hospital web application. The objective was to identify security weaknesses, demonstrate their potential impact within the approved scope, and recommend remediation measures.

## Objectives
- Perform web application reconnaissance.
- Assess authentication and access-control weaknesses.
- Conduct authorized SQL injection testing.
- Examine the security of accessible PDF documents.
- Assess password strength using password-auditing tools.
- Investigate exposed metadata and legacy backup files.
- Document findings and recommend security improvements.

## Scope and Authorization
- Target: `https://medirozahospital.com`
- Assessment type: Black-box penetration testing.
- Testing was conducted under NetworkWalks authorization.
- Testing was limited to the approved project scope.

## Project Milestones

### Milestone 1 – Initial Access
- Examined web application exposure.
- Reviewed publicly accessible website paths.
- Tested authentication behaviour.
- Identified authentication-related security weaknesses.

### Milestone 2 – Password Cracking
- Extracted hashes from the authorized PDF test files.
- Performed password auditing using wordlists.
- Used password-cracking tools, including John the Ripper.
- Reviewed the security implications of weak document passwords.

### Milestone 3 – Data Exposure and Reconnaissance
- Examined PDF metadata.
- Investigated an exposed legacy backup directory.
- Identified exposure of confidential organizational information.

### Milestone 4 – Reporting
- Documented identified vulnerabilities.
- Assigned risk ratings.
- Prepared remediation recommendations.

## Key Security Findings
The assessment identified the following categories of weaknesses:

1. Username enumeration.
2. SQL injection and authentication bypass.
3. Inadequate protection of confidential PDF documents.
4. Weak document passwords.
5. Sensitive information in document metadata.
6. Exposure of legacy backup files.
7. Exposure of confidential organizational information.

## Tools and Technologies
- Kali Linux
- Web browser
- WhatWeb
- John the Ripper
- ExifTool
- qpdf
- NetworkWalks Hash Calculator and Password Cracker

## Recommendations
- Use parameterized SQL queries.
- Implement secure authentication and session management.
- Apply appropriate access controls to confidential documents.
- Enforce strong, unique document passwords.
- Remove sensitive metadata before publishing documents.
- Disable directory listing.
- Remove backup files from publicly accessible directories.
- Regularly conduct security assessments.

## Learning Outcomes
This project improved my practical understanding of:

- Web application reconnaissance.
- Authentication security testing.
- SQL injection assessment.
- Password auditing.
- PDF metadata analysis.
- Sensitive data exposure.
- Vulnerability documentation and remediation.

## Disclaimer
This project was conducted as an authorized cybersecurity training exercise under the NetworkWalks program. All testing was restricted to the approved scope.

Confidential patient information, credentials, password hashes, employee records, shareholder information, and original database backups are intentionally excluded from this public repository.

---
**Program:** NetworkWalks Cybersecurity Internship  
**Project:** Week 4 – Penetration Testing
