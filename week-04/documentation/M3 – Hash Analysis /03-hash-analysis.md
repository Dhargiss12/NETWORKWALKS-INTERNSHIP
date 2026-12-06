# PDF Hash Analysis

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M3 – Hash Analysis
- **Assessment Type:** Offline Password Security Analysis
- **Environment:** Kali Linux

## Objective

To assess the password strength of an encrypted PDF document using its extracted password-verification hash.

## Tool Used

**John the Ripper**

Purpose: Offline password auditing and password-strength assessment.

## Methodology

1. Obtained the extracted PDF password-verification hash.
2. Prepared the hash for authorized offline auditing.
3. Conducted a dictionary-based password assessment using John the Ripper.
4. Examined the tool's output.
5. Recorded the assessment result without publishing the recovered password.

## Observations

John the Ripper reported a matching password candidate for one of the test PDF documents.

This indicated that the document's password was susceptible to the dictionary-based auditing approach used during the assessment.

## Security Relevance

Predictable passwords can weaken document encryption security.

If an encrypted document is obtained by an unauthorized party, weak password protection may allow access to its contents through offline password auditing.

## Assessment Classification

**Category:** Cryptographic Security Weakness

**Result:** Password candidate identified.

**Severity:** High (as assessed in the internship report).

## Evidence

- Password hash extraction screenshot.
- Sanitized John the Ripper assessment output.
- PDF access verification evidence, where available.

## Security Considerations

- Recovered passwords are excluded from the repository.
- Original password hashes are not published.
- Confidential PDF contents are excluded.
- Testing results are documented without exposing authentication secrets.

## Conclusion

The offline password assessment identified a matching password candidate for one test PDF document. This demonstrated the importance of strong, unpredictable document passwords and appropriate encryption practices.
