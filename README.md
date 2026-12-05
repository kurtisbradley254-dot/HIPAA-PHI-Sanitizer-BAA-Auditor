# HIPAA & HITRUST PHI Sanitizer + BAA Compliance Auditor
**Role:** Healthcare GRC Analyst & Privacy Compliance Architect | **Stack:** Python, Gemini API, Pydantic, Pandas, ipywidgets

[![Open In Colab](https://google.com)](https://colab.research.google.com/github/kurtisbradley254-dot/HIPAA-PHI-Sanitizer-BAA-Auditor/blob/main/HIPAA_PHI_Sanitizer_BAA_Auditor.ipynb)
)

## 1. Business & Regulatory Problem
Healthcare organizations evaluating third-party AI and clinical SaaS vendors face strict liability under the **HIPAA Privacy, Security, and Breach Notification Rules** (45 CFR Part 164), **NIST SP 800-66**, and **HITRUST CSF**. Pasting raw clinical intake notes into unvetted AI tools risks unauthorized Protected Health Information (PHI) disclosure, while onboarding vendors without an executed Business Associate Agreement (BAA) or 6-year audit log retention violates federal mandates.

## 2. Solution & Compliance Control Architecture
Built an automated HIPAA vendor and workflow auditing pipeline that redacts Safe Harbor PHI identifiers prior to AI inference and enforces deterministic regulatory hard stops:

| Safeguard / Compliance Control | Regulatory Mapping | Verified Result |
| :--- | :--- | :--- |
| **1. Pre-Call Safe Harbor PHI Redaction** | **45 CFR § 164.514(b)(2)** (HIPAA Safe Harbor De-Identification) | Automatically detected and masked SSN, MRN, DOB/dates, phone, email, and IP identifiers prior to external LLM processing. |
| **2. API Resilience & Fallback** | **45 CFR § 164.308(a)(7)** (Contingency & Availability Controls) | Implemented automated retry and model fallback across Gemini endpoints to guarantee uninterrupted audit workflows. |
| **3. Deterministic BAA & Encryption Hard-Stop** | **45 CFR § 164.504(e)** (BAA), **§ 164.312(a)(2)(iv)** (Encryption), **NIST SP 800-66**, **HITRUST CSF** | Enforced strict schema validation; automatically blocked `QuickScribe` (`CRITICAL_NON_COMPLIANT`) for lacking an executed BAA and flagged `MediSync` (`PARTIAL_GAP`) under `45 CFR § 164.316(b)(2)(i)` for 30-day vs. 6-year log retention. |
| **4. Privacy Officer Sign-Off & Audit Trail** | **45 CFR § 164.316** (Documentation & Audit Accountability) | Interactive `ipywidgets` Privacy Officer dashboard exported `hipaa_approved_vendors.csv` (`CloudRad`) separately from `hipaa_audit_findings.csv` with documented remediation instructions. |

## 3. Repository Deliverables
* `HIPAA_PHI_Sanitizer_BAA_Auditor.ipynb` — Full interactive Google Colab HIPAA auditing pipeline.
* `hipaa_approved_vendors.csv` — Vendors verified with signed BAAs, AES-256/TLS encryption, and compliant breach SLAs.
* `hipaa_audit_findings.csv` — Complete regulatory audit log mapping findings to CFR citations, HITRUST domains, and Privacy Officer remediation notes.
## 4. Key Findings, Reasoning & Recommendations
* **Finding 1 (Missing Business Associate Agreement):** `QuickScribe Ambient Clinical Notes App` handles clinical audio/ePHI but refuses to execute a HIPAA BAA (`CRITICAL_NON_COMPLIANT`, `45 CFR § 164.504(e)`).
  * **Reasoning & Recommendation:** Enforced an immediate `BLOCK_PHI_ACCESS` hard stop; recommended halting clinical pilot onboarding until a signed BAA and breach notification SLA are executed.
* **Finding 2 (Audit Log Retention Gap):** `MediSync Appointment Reminder SMS Gateway` had an active BAA and minimum-necessary payload filtering, but retained audit logs for only 30 days (`PARTIAL_GAP`, `45 CFR § 164.316(b)(2)(i)`).
  * **Reasoning & Action:** Placed on `CONDITIONAL_REMEDIATION` with a mandatory Privacy Officer directive to extend audit documentation retention from 30 days to 6 years.
  * 
