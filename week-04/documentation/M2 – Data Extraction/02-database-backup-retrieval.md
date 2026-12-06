# Database Backup Retrieval Assessment

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M2 – Data Extraction
- **Assessment Type:** Database Backup Retrieval
- **Environment:** Kali Linux

## Objective

To verify whether the identified database backup could be retrieved through the web server and determine the nature of the exposed resource.

## Methodology

1. Reviewed the identified database backup resource.
2. Submitted an HTTP request to the resource.
3. Examined the HTTP response status.
4. Verified that the returned resource was a SQL backup.
5. Inspected the backup structure within the authorized lab environment.

## Observations

The database backup resource returned a successful HTTP response.

| Parameter | Observation |
|---|---|
| Resource | Database backup |
| HTTP Response | 200 OK |
| File Format | SQL |
| Retrieval | Successful |
| Authentication | No authentication challenge observed |

The retrieved SQL backup contained database definitions and records associated with the application.

## Security Impact

Publicly retrievable database backups can expose information that is normally protected by application authentication and authorization controls.

Potential consequences include:

- Unauthorized access to organizational records.
- Exposure of employee information.
- Disclosure of financial information.
- Privacy violations.
- Targeted phishing and identity misuse.

## Assessment Result

**Confirmed Observation:** Database backup publicly retrievable.

**Severity:** Critical (as assessed in the internship report).

## Evidence

- `W4-SS-4-DB-BACKUP.png`
- Supporting HTTP response evidence.

## Data Handling

The assessment documentation excludes individual database records, personal identifiers, credentials and confidential information.

Only structural observations and sanitized aggregate results are retained.

## Conclusion

The retrieval assessment confirmed that the database backup was accessible through the web server without an observed authentication challenge. This represented a significant risk to the confidentiality of the information stored in the backup.
