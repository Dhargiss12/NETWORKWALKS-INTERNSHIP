# Hash Analysis – Assessment Summary

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M3 – Hash Analysis
- **Assessment Type:** PDF Cryptographic Security Assessment

## 1. Assessment Overview

The hash analysis phase focused on examining password-protected PDF documents and preparing their password-verification information for offline security assessment.

The assessment included encryption inspection, hash extraction and dictionary-based password auditing.

## 2. Tools and Their Roles

| Tool | Purpose |
|---|---|
| Kali Linux | Testing environment |
| qpdf | PDF encryption inspection |
| ExifTool | Document metadata inspection |
| pdf2john | PDF hash extraction |
| John the Ripper | Offline password auditing |

## 3. Assessment Results

| Assessment Activity | Result |
|---|---|
| PDF encryption inspection | Completed |
| Password-verification hash extraction | Successful |
| Offline password auditing | Completed |
| Password candidate identification | Successful for one test PDF |
| Password verification | Requires corresponding sanitized access evidence |

## 4. Security Implications

The assessment demonstrated that password-protected documents may still be vulnerable to password guessing when weak or predictable passwords are used.

Potential consequences include:

- Unauthorized document access.
- Confidential information exposure.
- Loss of document confidentiality.
- Exposure of sensitive organizational records.

## 5. Recommendations

1. Use strong and unique document passwords.
2. Avoid predictable passwords and common dictionary words.
3. Apply appropriate PDF encryption settings.
4. Restrict access to confidential documents independently of password protection.
5. Establish secure password-management practices.
6. Review document security before distribution.

## 6. Evidence Handling

The following information must remain excluded from the public repository:

- Original password-verification hashes.
- Recovered passwords.
- Confidential PDF contents.
- Sensitive document metadata.
- Personal or organizational identifiers.

Only sanitized screenshots and non-sensitive testing observations should be published.

## 7. Conclusion

The M3 assessment demonstrated the relationship between password strength, hash extraction and document confidentiality.

The identification of a password candidate through offline auditing highlighted the importance of strong document passwords and appropriate encryption configurations.

**Next Milestone:** M4 – Password Assessment.
