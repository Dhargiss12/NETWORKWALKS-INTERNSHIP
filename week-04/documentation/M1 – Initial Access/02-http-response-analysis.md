# HTTP Response Analysis

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M1 – Initial Access
- **Assessment Area:** HTTP Response Analysis

## Objective
To inspect the HTTP response returned by the target homepage and identify information disclosed through response headers and HTML metadata.

## Testing Details

| Parameter | Result |
|---|---|
| HTTP Method | GET |
| Endpoint | `/` |
| Status Code | 200 OK |
| Web Server | LiteSpeed |
| CMS Indicator | Mediroza CMS 1.4.2 |
| Content-Type | text/html |

## Methodology
1. Intercepted the homepage request using Burp Suite.
2. Examined the HTTP request and response.
3. Reviewed the response headers.
4. Identified the server software and CMS indicator.

## Observations
The homepage returned an HTTP 200 OK response.

The response headers and HTML metadata disclosed:
- Web server software: LiteSpeed.
- CMS indicator: Mediroza CMS 1.4.2.
- Content type: text/html.

## Security Relevance
Technology disclosure can assist reconnaissance by revealing information about the application's technology stack.

Exposed version information may help guide further assessment if corresponding software vulnerabilities exist.

## Assessment Classification
**Informational – Technology Disclosure**

No exploitable vulnerability was confirmed through this observation.

## Evidence
- Burp Suite HTTP History screenshot.

## Conclusion
HTTP response inspection successfully identified technology indicators associated with the target web application.
