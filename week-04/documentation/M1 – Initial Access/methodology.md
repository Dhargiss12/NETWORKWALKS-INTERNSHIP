# Web Application Security Assessment Methodology

## 1. Overview

This document describes the methodology followed during the Mediroza General Hospital web application security assessment conducted as part of the Networkwalks Cybersecurity Internship.

## 2. Assessment Workflow

### Phase 1 – Initial Reconnaissance
- Access the target homepage.
- Inspect HTTP responses and headers.
- Identify technology indicators.
- Examine HTML source.
- Discover application endpoints.
- Inspect publicly accessible pages.

### Phase 2 – Authentication Assessment
- Inspect staff authentication interfaces.
- Inspect patient authentication interfaces.
- Examine authentication-related behaviour.
- Document observed security weaknesses, if any.

### Phase 3 – Data and Resource Exposure Assessment
- Examine the database backup resource.
- Assess resource accessibility.
- Evaluate potential information exposure.
- Document supporting evidence.

### Phase 4 – Hash and Password Assessment
- Identify PDF-related hashes.
- Examine password protection mechanisms.
- Document testing observations.
- Evaluate potential document security risks.

### Phase 5 – Reporting
- Organise testing evidence.
- Document assessment findings.
- Classify observations.
- Recommend security improvements.
- Prepare the final assessment report.

## 3. Evidence Collection

Evidence was collected through screenshots and testing observations.

Each documented finding should include:
- Assessment objective.
- Testing methodology.
- Observations.
- Security relevance.
- Assessment classification.
- Supporting evidence.

## 4. Assessment Limitations

The assessment is limited to the authorized internship lab environment and the activities documented in this repository.

Only verified observations are treated as assessment findings. The absence of a confirmed vulnerability in a particular test does not establish that the entire application is secure.

## 5. Ethical Considerations

- Testing must remain within the authorized scope.
- Confidential information must not be published.
- Credentials and passwords must be excluded from public evidence.
- Sensitive records must be redacted.
- Assessment results must be documented accurately.
