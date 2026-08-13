# digital-health-security-notes
​A case study and security analysis on digital health workflows, data protection, and operational risks in a clinical setting.
# Physical Data Privacy Case Study: Paper Sign-In Logs in Healthcare

## Overview
An observational study on physical data exposure and privacy risks associated with manual paper sign-in logs in a primary health center.

---

## The Observation
Upon entry for consultation, visitors write their details into a shared paper record book. 
The log collects:
* Full Name
* Student Registration Number
* Phone Number
* Age & Department

Because everyone writes sequentially in the same open logbook, any individual signing in can clearly view the personal details (PII) of every person who arrived before them.

---

## The Security Risk
* **Exposure of PII:** Sensitive personal details (phone numbers, reg numbers, age) are visible to unauthorized visitors.
* **Risk of Social Engineering & Reconnaissance:** An attacker could easily take a photo of the logbook to gather target details for targeted phishing, impersonation, or harassment.
* **Lack of Confidentiality:** Healthcare privacy requires that patient visits remain confidential. A public logbook breaks patient-provider confidentiality before consultation even begins.

---

## Simple Solutions & Mitigations

### 1. Low-Tech / Immediate Fixes
* **Individual Sign-In Slips:** Use small paper slips or index cards for visitors to fill out and drop into a secure box or hand directly to the receptionist.
* **Privacy Clipboard Cover:** Use a clipboard with a physical flap cover so only the current line being written on is visible.

### 2. Digital Alternative
* **Digital Kiosk / Tablet Intake:** Replace the paper book with a simple offline form or tablet interface where entries are hidden immediately upon submission.

---
*Note: This study is completely anonymized and written for educational and data privacy research purposes.*
