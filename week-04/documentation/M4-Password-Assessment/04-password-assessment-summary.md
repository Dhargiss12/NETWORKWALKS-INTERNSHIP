# PDF Password Assessment – Summary

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M4 – Password Assessment
- **Assessment Type:** PDF Password Security Assessment
- **Testing Environment:** Kali Linux

## 1. Assessment Overview

The M4 assessment focused on evaluating the password protection of PDF documents provided within the authorized internship lab.

The testing activities involved offline password auditing and examination of password-related security observations.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Testing environment |
| John the Ripper | Offline password auditing |
| pdf2john | PDF hash extraction |
| qpdf | PDF encryption inspection |

## 3. Assessment Results

| Document | Assessment Result |
|---|---|
| Report 1 | Matching password candidate reported |
| Report 2 | Individual result requires verification |
| Report 3 | Individual result requires verification |

## 4. Security Impact

Weak document passwords may allow unauthorized individuals to access confidential documents.

Potential consequences include:

- Unauthorized document access.
- Confidential information disclosure.
- Privacy violations.
- Exposure of organizational records.
- Compromise of document confidentiality.

## 5. Overall Finding

**Finding:** Weak PDF Password Protection

**Category:** Cryptographic Security Weakness

**Severity:** High (as assessed in the internship report).

**Validation:** A matching password candidate was reported for one test PDF.

## 6. Recommendations

1. Use strong and unique document passwords.
2. Avoid common dictionary words and predictable combinations.
3. Apply appropriate PDF encryption configurations.
4. Restrict access to confidential documents independently of password protection.
5. Implement secure document-generation and password-management practices.
6. Periodically review document security configurations.

## 7. Evidence and Confidentiality

All assessment evidence must be sanitized before publication.

The following information is excluded:

- Recovered passwords.
- Original password-verification hashes.
- Confidential PDF contents.
- Sensitive document metadata.
- Personal identifiers.

## 8. Conclusion

The PDF password assessment demonstrated the importance of strong password protection for confidential documents.

The identification of a matching password candidate during offline auditing highlighted the risks associated with weak or predictable passwords.

The assessment reinforces the need for appropriate document encryption, secure password practices and controlled access to sensitive files.
