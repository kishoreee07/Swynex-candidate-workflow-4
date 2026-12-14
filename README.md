# Task 04 – Test and Deploy Demo
## Run
1. Extract ZIP and open `index.html` in Chrome/Edge/Firefox.
2. Choose Viewer, Recruiter, or Guest.
3. As Recruiter, try permitted and invalid status transitions and observe the QA event log.
4. Guest role hides application data; Viewer is read-only.

## Task requirements
The task asks to test invalid transitions and unauthorized access before demo deployment, provide QA report and demo, at least 3 validation cases with expected/observed results/evidence, and document reproducible setup.

## Status-transition assumption
Pending → Open or Closed; Open → Closed; Closed is terminal. This is a project-defined demo rule, not explicitly provided by the source dataset.

## Files
- index.html: runnable interactive demo
- practice-data.csv: supplied 24 synthetic records
- applications.json: working data copy
- data-dictionary.csv and mock-input.json: supplied input references
- validation-template.csv: supplied validation template
- validation-results.csv: QA matrix
- QA-report.md: QA scope, findings, assumptions, limits
- validation-evidence.txt: implementation evidence notes

## Limitations
Role selection and access restrictions are frontend simulations, not secure authentication or server-side authorization. Do not use real applicant data. No production hosting/deployment was performed. Capture actual browser screenshots before claiming independent manual test evidence.
