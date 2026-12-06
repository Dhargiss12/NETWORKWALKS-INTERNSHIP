# Security Recommendations and Remediation

## 1. Overview

This document provides security recommendations based on the observations recorded during the Mediroza General Hospital web application assessment.

Recommendations are preventive unless a corresponding vulnerability has been verified.

## 2. Technology Information Disclosure

**Related Finding:** M1 – Finding 001

### Recommendations
- Review HTTP response headers for unnecessary technology disclosure.
- Avoid exposing detailed software version information where unnecessary.
- Keep server software and CMS components updated.
- Monitor relevant security advisories.

## 3. Application Endpoint Discovery

**Related Finding:** M1 – Finding 002

### Recommendations
- Enforce authentication on protected application resources.
- Implement server-side authorization checks.
- Use secure session management.
- Apply appropriate access restrictions to staff and patient functionality.
- Do not rely on obscurity of URLs as an access-control mechanism.

## 4. Public Information Management

**Related Findings:** M1 – Findings 003, 004 and 005

### Recommendations
- Review publicly accessible information periodically.
- Ensure confidential internal information is not accidentally published.
- Avoid exposing sensitive personal or operational information.
- Maintain appropriate privacy practices for published content.

**Assessment Note:** The reviewed About, Doctors and Contact pages contained information described as publicly accessible. No confirmed vulnerability was identified in these assessments.

## 5. General Web Application Security

- Enforce HTTPS across the application.
- Implement secure authentication mechanisms.
- Apply least-privilege access controls.
- Protect sensitive files and backup resources.
- Store passwords using appropriate secure password hashing.
- Maintain updated server and application components.
- Monitor suspicious application activity.
- Conduct periodic security assessments.

## 6. Verification and Retesting

After remediation:
1. Repeat the original test.
2. Verify whether the identified weakness has been addressed.
3. Capture updated evidence.
4. Document the retest result.
5. Update the finding status.

## 7. Conclusion

Applying these recommendations can improve the security posture of the application and reduce potential risks associated with technology disclosure, unauthorized access, information exposure and document security.
