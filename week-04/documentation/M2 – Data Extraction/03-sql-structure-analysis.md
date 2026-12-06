# SQL Database Structure Analysis

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M2 – Data Extraction
- **Assessment Type:** Database Structure Inspection

## Objective

To inspect the retrieved SQL backup and identify its database structure, including the tables and categories of information stored within it.

## Methodology

1. Examined the retrieved SQL backup within the authorized lab environment.
2. Inspected the SQL database definitions.
3. Identified the available table names.
4. Reviewed the general structure of the identified tables.
5. Categorized the information without reproducing confidential records.

## Observations

The SQL backup contained two major tables:

### 1. Staff Table

The Staff table contained employee-related records.

Identified data categories included:

- Employee names.
- Job titles.
- Departments.
- Contact information.
- National identification fields.
- Monthly salary information.
- Joining dates.

### 2. Shareholders Table

The Shareholders table contained shareholder-related records.

Identified data categories included:

- Shareholder identities.
- Ownership percentages.
- Number of shares.
- Share classifications.

## Database Structure Summary

| Database Table | Record Count | General Data Category |
|---|---:|---|
| Staff | 30 | Employee and organizational information |
| Shareholders | 10 | Ownership and financial information |
| **Total** | **40** | **Organizational records** |

## Security Relevance

The identified database structure demonstrated that the exposed backup contained more than basic application configuration information.

It included employee-related and shareholder-related data categories.

Unauthorized access to these records could affect organizational confidentiality and expose individuals to privacy risks.

## Assessment Classification

**Category:** Sensitive Data Exposure

**Severity:** Critical (as assessed in the internship report)

## Evidence

- SQL backup structure inspection.
- `W4-SS-4-DB-BACKUP.png`

## Data Protection Measures

- Individual records are not reproduced.
- Personal identifiers are excluded.
- Salary details are not associated with individual employees.
- Shareholder identities are not disclosed.
- No raw database dump is included in the public repository.

## Conclusion

SQL structure inspection identified two major tables containing employee and shareholder information. The findings demonstrated the potential impact of publicly accessible database backups on organizational confidentiality.
