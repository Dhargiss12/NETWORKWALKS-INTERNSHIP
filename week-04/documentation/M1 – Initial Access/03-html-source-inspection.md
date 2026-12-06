# HTML Source Inspection and Endpoint Discovery

## Project Information
- **Project:** Mediroza General Hospital
- **Milestone:** M1 – Initial Access
- **Assessment Area:** Application Endpoint Discovery

## Objective
To inspect the homepage HTML source and identify application routes and publicly referenced resources.

## Methodology
1. Accessed the target homepage.
2. Inspected its HTML source through Burp Suite.
3. Examined referenced links and application routes.
4. Documented the discovered endpoints.

## Discovered Endpoints

| Endpoint | Identified Purpose |
|---|---|
| `/about.html` | Hospital information |
| `/doctors.html` | Medical professionals |
| `/contact.html` | Contact information |
| `/staff/login.php` | Staff authentication |
| `/patient/login.php` | Patient authentication |
| `/styles.css` | Stylesheet resource |

## Observations
The homepage HTML source revealed multiple application routes.

Two authentication-related endpoints were identified:
- Staff login interface.
- Patient login interface.

## Security Relevance
Endpoint discovery helps establish the application's attack surface.

Authentication endpoints require further examination of authentication mechanisms, session handling and access-control enforcement.

The discovery of an endpoint alone does not establish a vulnerability.

## Assessment Classification
**Informational – Application Surface Discovery**

## Evidence
- Homepage HTML source captured using Burp Suite.

## Conclusion
HTML source inspection identified publicly referenced application routes and provided useful information for subsequent assessment activities.
