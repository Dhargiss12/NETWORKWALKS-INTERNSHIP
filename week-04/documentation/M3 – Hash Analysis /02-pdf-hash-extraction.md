# PDF Password Hash Extraction

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M3 – Hash Analysis
- **Assessment Type:** PDF Hash Extraction
- **Environment:** Kali Linux

## Objective

To extract the password-verification hash from an encrypted PDF document for authorized offline password-strength assessment.

## Tool Used

**pdf2john**

Purpose: Extracts password-verification information from supported PDF documents into a format suitable for password auditing.

## Methodology

1. Selected the encrypted PDF test document.
2. Examined the document's password protection.
3. Used pdf2john for password-verification hash extraction.
4. Checked whether the extraction process completed successfully.
5. Preserved the extracted hash for the authorized offline assessment.

## Observations

The password-verification hash was successfully extracted from the test PDF.

The extracted information was subsequently used in the offline password auditing phase.

## Security Relevance

Password-verification hashes can be used in offline password-strength assessments.

If a document uses a weak or predictable password, an attacker who obtains the document and its associated verification data may have an opportunity to recover the password.

## Assessment Result

**Result:** Hash extraction successful.

**Classification:** Informational – Cryptographic Assessment Activity.

## Evidence

- `W4-SS-5-REPORT-1-HASH.png`
- Sanitized hash extraction screenshot.

## Data Protection

- Do not publish the complete extracted hash.
- Do not publish recovered passwords.
- Exclude confidential document contents.
- Retain only sanitized testing evidence.

## Conclusion

Hash extraction was completed successfully, providing the required input for the subsequent offline password-strength assessment.
