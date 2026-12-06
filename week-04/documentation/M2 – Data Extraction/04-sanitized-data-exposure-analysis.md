# Sanitized Data Exposure Analysis

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M2 – Data Extraction
- **Assessment Type:** Sensitive Data Exposure Analysis

## Objective

To evaluate the potential confidentiality impact of the publicly retrievable database backup by examining its record categories and generating a sanitized summary.

## Methodology

1. Reviewed the identified SQL database tables.
2. Recorded the number of records in each table.
3. Identified the general categories of stored information.
4. Calculated non-identifying aggregate statistics.
5. Excluded personal identifiers and individual confidential records from the assessment documentation.

## 1. Staff Data Analysis

The Staff table contained 30 records.

The identified information categories included:

- Employee information.
- Department and job details.
- Contact information.
- National identification fields.
- Salary information.
- Employment dates.

### Sanitized Financial Summary

| Metric | Result |
|---|---:|
| Total Staff Records | 30 |
| Total Monthly Payroll | ZAR 2,027,000 |
| Average Monthly Salary | ZAR 67,566.67 |
| Median Monthly Salary | ZAR 45,000 |
| Lowest Monthly Salary | ZAR 19,000 |
| Highest Monthly Salary | ZAR 160,000 |

No individual salary or employee identity is disclosed.

## 2. Shareholder Data Analysis

The Shareholders table contained 10 records.

The identified information categories included:

- Shareholder identities.
- Ownership percentages.
- Number of shares.
- Share classifications.

### Sanitized Summary

| Metric | Result |
|---|---:|
| Total Shareholder Records | 10 |
| Total Ownership Represented | 100% |
| Total Shares Represented | 1,000,000 |

Individual shareholder identities and ownership details are excluded.

## 3. Security Impact Assessment

The database backup exposed information relating to both employees and organizational ownership.

Potential consequences include:

### Privacy Impact
Exposure of employee contact details and identification information could create privacy and identity misuse risks.

### Financial Information Exposure
Salary and ownership-related information could reveal confidential organizational and financial details.

### Targeted Social Engineering
Exposed employee and organizational information could assist attackers in developing targeted phishing attempts.

### Organizational Confidentiality
Unauthorized access to internal database records could compromise the confidentiality of organizational information.

## 4. Assessment Classification

**Category:** Sensitive Data Exposure / Security Misconfiguration

**Severity:** Critical (as assessed in the internship report)

**Validation Status:** Public database backup retrieval and the presence of Staff and Shareholders tables were documented in the assessment.

## 5. Data Sanitization

The following information is intentionally excluded from this repository:

- Employee names and personal identifiers.
- Telephone numbers and email addresses.
- National identification numbers.
- Individual salary records.
- Shareholder identities.
- Individual ownership details.
- Credentials and authentication secrets.
- Raw SQL database contents.

Only non-identifying aggregate statistics are documented.

## 6. Remediation Recommendations

1. Remove database backups from publicly accessible web directories.
2. Store backups in access-controlled locations outside the web root.
3. Restrict access to database export and backup files.
4. Review web-server access logs for unauthorized retrieval.
5. Investigate whether exposed credentials or secrets require rotation.
6. Implement periodic checks for accidentally published backup files.
7. Establish secure backup storage and retention policies.

## 7. Conclusion

The sanitized analysis demonstrated that the publicly retrievable SQL backup contained employee-related and shareholder-related information.

The presence of personal, financial and organizational data increased the potential impact of the exposure.

This assessment highlights the importance of protecting database backups through appropriate storage, access restrictions and continuous security monitoring.

All individual records have been excluded from this documentation to preserve confidentiality.
