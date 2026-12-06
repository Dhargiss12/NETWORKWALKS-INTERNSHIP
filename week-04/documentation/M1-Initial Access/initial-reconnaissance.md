# M1 – Initial Reconnaissance and Application Discovery

**Project:** Mediroza General Hospital  
**Assessment:** Web Application Security Assessment  
**Internship:** Networkwalks Cybersecurity Internship – Week 04

## 1. Objective

The objective of this phase was to establish an initial understanding of the target web application by examining its HTTP responses, identifying technology indicators, inspecting publicly accessible pages, and discovering application endpoints.

## 2. Finding 001 – Homepage HTTP Response Analysis

**Endpoint:** `/`  
**Method:** GET  
**HTTP Status:** 200 OK  
**Web Server:** LiteSpeed  
**CMS Indicator:** Mediroza CMS 1.4.2  
**Content-Type:** text/html

### Observation

The homepage was successfully accessed and returned an HTTP 200 OK response.

Inspection of the HTTP response headers and HTML metadata revealed information about the web server software and CMS identifier.

### Security Relevance

Technology disclosure may assist reconnaissance by revealing details about the application's underlying technology stack.

If exact software versions are exposed and correspond to known vulnerabilities, this information may help guide further security assessment.

### Classification

Informational – Technology Disclosure

### Evidence

Burp Suite HTTP History screenshot.

---

## 3. Finding 002 – HTML Source Inspection and Endpoint Discovery

**Source:** Homepage HTML  
**CMS Indicator:** Mediroza CMS 1.4.2  
**Web Server:** LiteSpeed

### Discovered Endpoints

| Endpoint | Identified Purpose |
|---|---|
| `/about.html` | Hospital information |
| `/doctors.html` | Medical professionals |
| `/contact.html` | Contact information |
| `/staff/login.php` | Staff authentication |
| `/patient/login.php` | Patient authentication |
| `/styles.css` | Stylesheet resource |

### Observation

Inspection of the homepage HTML source revealed multiple application routes, including separate authentication endpoints for staff and patients.

### Security Relevance

The discovered endpoints provide an overview of the application's accessible attack surface.

The authentication routes warrant further assessment of authentication controls, session management, and access restrictions.

### Classification

Informational – Application Surface Discovery

### Evidence

Homepage HTML source inspected through Burp Suite.

---

## 4. Finding 003 – About Page Inspection

**Endpoint:** `/about.html`  
**Method:** GET  
**HTTP Status:** 200 OK  
**Web Server:** LiteSpeed  
**CMS Indicator:** Mediroza CMS 1.4.2

### Observation

The publicly accessible About page displayed organisational information, including:

- Hospital history.
- Bed capacity.
- Specialist count.
- Medical departments.
- Accreditation information.

### Security Relevance

This information may contribute to organisational reconnaissance.

However, the observed information appears intended for public access and does not independently establish a security weakness.

### Classification

Informational – Publicly Available Information

### Vulnerability Status

No confirmed vulnerability identified.

### Evidence

About page inspection screenshot.

---

## 5. Finding 004 – Doctors Page Inspection

**Endpoint:** `/doctors.html`  
**Method:** GET  
**HTTP Status:** 200 OK  
**Web Server:** LiteSpeed  
**CMS Indicator:** Mediroza CMS 1.4.2

### Observation

The publicly accessible Doctors page displayed six medical professionals, including their designations and specialisations.

### Security Relevance

The information provides publicly available details about the hospital's medical professionals.

No confirmed security weakness was identified during this inspection.

### Classification

Informational – Publicly Available Information

### Vulnerability Status

No confirmed vulnerability identified.

### Evidence

Doctors page inspection screenshot.

---

## 6. Finding 005 – Contact Page Inspection

**Endpoint:** `/contact.html`  
**Method:** GET  
**HTTP Status:** 200 OK  
**Web Server:** LiteSpeed  
**CMS Indicator:** Mediroza CMS 1.4.2

### Observation

The publicly accessible Contact page displayed:

- Hospital address.
- Telephone number.
- Email address.
- Operating hours.

### Security Relevance

The information is intended for public communication and does not independently establish a security vulnerability.

### Classification

Informational – Publicly Available Information

### Vulnerability Status

No confirmed vulnerability identified.

### Evidence

Contact page inspection screenshot.

---

## 7. M1 Summary

| Finding | Assessment Area | Classification |
|---|---|---|
| 001 | HTTP Response Analysis | Informational |
| 002 | Endpoint Discovery | Informational |
| 003 | About Page Inspection | Informational |
| 004 | Doctors Page Inspection | Informational |
| 005 | Contact Page Inspection | Informational |

### Phase Conclusion

The initial reconnaissance phase established basic visibility into the target application's technology indicators, publicly accessible resources, and application endpoints.

The assessment identified separate staff and patient authentication routes for further examination.

No confirmed exploitable vulnerability was established through Findings 001–005.

**Next Phase:** Authentication and application access-control assessment.

---

*All observations are based on the documented assessment activities and available evidence.*
