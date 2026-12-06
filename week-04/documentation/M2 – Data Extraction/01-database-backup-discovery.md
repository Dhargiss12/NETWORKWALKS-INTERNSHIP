# Database Backup Discovery

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M2 – Data Extraction
- **Assessment Type:** Database Resource Discovery
- **Testing Environment:** Kali Linux
- **Assessment Method:** Black-Box Penetration Testing

## Objective

To identify potentially exposed database backup resources associated with the target web application and evaluate their accessibility.

## Methodology

1. Examined publicly accessible application resources.
2. Identified a database backup resource associated with the target application.
3. Inspected the resource using HTTP requests.
4. Recorded the server response.
5. Evaluated whether authentication was required to retrieve the resource.

## Observations

During the assessment, a database backup resource associated with the application was identified.

An HTTP request to the resource returned:

- **HTTP Status:** 200 OK
- **Resource Type:** SQL Database Backup
- **Authentication Challenge:** None observed during retrieval

The successful response indicated that the backup resource was publicly retrievable through the web server.

## Security Relevance

Database backup files may contain sensitive information, including personal records and confidential organizational data.

If such resources are accessible without appropriate authorization, unauthorized individuals may retrieve information that should remain protected.

## Assessment Classification

**Category:** Sensitive Data Exposure / Security Misconfiguration

**Severity:** Critical (as assessed in the internship report)

## Evidence

- Database backup assessment screenshot.
- HTTP response showing successful resource retrieval.

## Conclusion

The assessment identified a publicly retrievable database backup resource. This observation established a significant information exposure risk and required further inspection of the backup structure.
