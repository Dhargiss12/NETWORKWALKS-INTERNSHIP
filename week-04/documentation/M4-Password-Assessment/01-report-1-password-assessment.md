# Report 1 – PDF Password Assessment

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M4 – Password Assessment
- **Assessment Type:** PDF Password Security Testing
- **Environment:** Kali Linux
- **Tool:** John the Ripper

## Objective

To evaluate the password protection of the first encrypted PDF document through authorized offline password auditing.

## Methodology

1. Selected the first encrypted PDF test document.
2. Used the password-verification hash obtained during M3.
3. Prepared the extracted hash for offline auditing.
4. Performed dictionary-based password testing using John the Ripper.
5. Examined the tool output.
6. Recorded the result without publishing the recovered password.

## Observations

John the Ripper reported a matching password candidate for the test document.

This demonstrated that the document's password was susceptible to the dictionary-based auditing approach used during the assessment.

## Security Impact

Weak PDF passwords can reduce document confidentiality.

If an unauthorized individual obtains both the encrypted document and the ability to perform offline password auditing, predictable passwords may allow access to protected contents.

## Assessment Result

- **Hash extraction:** Successful.
- **Password candidate:** Identified.
- **Assessment Status:** Matching candidate reported.
- **Severity:** High (as assessed in the internship report).

## Evidence

- `W4-SS-5-REPORT-1-HASH.png`
- `W4-SS-6-REPORT-1-PASSWORD.png`

## Security Recommendations

- Use strong and unique PDF passwords.
- Avoid dictionary words and predictable combinations.
- Apply appropriate PDF encryption settings.
- Restrict access to confidential documents independently of password protection.

## Data Protection

The recovered password and original hash are intentionally excluded from this repository.

## Conclusion

The assessment identified a matching password candidate for Report 1 using offline dictionary-based auditing. This demonstrates the importance of strong password selection when protecting confidential PDF documents.
