# Third-Party AI Vendor Due Diligence Checklist & Risk Scorecard

**Vendor / Product Evaluated:** FinSummarize AI (Enterprise Financial Document Summarization SaaS)  
**Business Sponsor:** Corporate Finance & Treasury Operations  
**Assessor:** DeVin Sanford, AI GRC & Security Analyst  
**Frameworks Applied:** NIST AI RMF 1.0 (GOVERN 6 / MANAGE 3), NIST SP 800-53 Rev. 5 (SA-9, SR-3), OWASP Top 10 for LLMs  
**Assessment Status:** Conditionally Approved (Inherent Risk: **High** ➔ Residual Risk: **Low-Moderate**)

---

## 1. Use Case & Data Classification Intake

| Intake Attribute | Assessment Finding | Risk Impact |
| :--- | :--- | :--- |
| **Intended Business Purpose** | Summarize quarterly earnings transcripts, vendor contracts, and internal financial variance reports. | Medium |
| **Data Classification** | Confidential Internal Financial Data; **No** PCI-DSS, HIPAA, or customer PII permitted in Phase 1. | High |
| **Deployment Architecture** | Vendor-hosted multi-tenant SaaS calling foundational LLM APIs via TLS 1.3. | High |
| **Autonomy Level** | Decision-support only; outputs require human analyst review prior to executive distribution. | Low |

---

## 2. Technical & Governance Due Diligence Scorecard

| Domain | Control Question / Requirement | Vendor Evidence Provided | Status | Control Mapping |
| :--- | :--- | :--- | :---: | :--- |
| **1. Data Privacy & Model Training** | Does the vendor contractually guarantee customer prompts and uploaded documents are **excluded** from foundational model training? | Master Services Agreement (MSA) lacked explicit opt-out; **remediated via Zero-Data-Retention (ZDR) Addendum**. | ⚠️ Remediated | NIST AI RMF `GOVERN 6.1`<br>NIST 800-53 `SA-9` |
| **2. Data Retention & Encryption** | Is data encrypted in transit (TLS 1.2+) and at rest (AES-256), with immediate prompt purge post-inference? | SOC 2 Type II report confirms AES-256 at rest and TLS 1.3 in transit; ZDR configures 0-day inference log retention. | ✅ Pass | NIST 800-53 `SC-8`, `SC-28` |
| **3. Identity & Access Control** | Does the platform enforce SAML 2.0 / OIDC Single Sign-On (SSO) and Role-Based Access Control (RBAC)? | Supports Microsoft Entra ID SSO with SCIM provisioning and conditional access enforcement. | ✅ Pass | NIST 800-53 `AC-2`, `IA-2` |
| **4. Prompt Injection & Output Security** | Are input guardrails and output sanitization implemented against indirect prompt injection in uploaded PDFs? | Vendor utilizes dual-layer input classifier and strips active hyperlinks/scripts from generated summaries. | ✅ Pass | OWASP LLM01, LLM02<br>NIST AI RMF `MEASURE 2.7` |
| **5. Sub-Processor Transparency** | Are all downstream LLM API providers and cloud sub-processors disclosed with 30-day change notice? | Sub-processor list disclosed (AWS US-East + Enterprise LLM API endpoint with ZDR); 30-day SLA added. | ✅ Pass | NIST 800-53 `SR-3`, `SR-6` |
| **6. Audit Logging & Monitoring** | Are user prompts, document uploads, and admin configuration changes logged and exportable to our SIEM? | Immutable JSON audit logs exportable via API to enterprise SIEM (Splunk/Sentinel) with 1-year retention. | ✅ Pass | NIST 800-53 `AU-2`, `AU-6`<br>NIST AI RMF `MEASURE 4.1` |
| **7. Hallucination & Accuracy Controls** | Does the UI provide inline source citations linking summary claims back to exact source document pages? | Paragraph-level citation anchors verified during UAT sandbox testing; eliminates unverified financial figures. | ✅ Pass | OWASP LLM09<br>NIST AI RMF `MEASURE 2.5` |

---

## 3. Remediation Conditions Required Prior to Production Go-Live
1. **Contractual (Mandatory):** Execute the **Zero-Data-Retention (ZDR) & No-Training Data Processing Addendum (DPA)** prohibiting vendor and downstream LLM sub-processors from retaining prompts or training on enterprise data.
2. **Technical (Mandatory):** Enforce **Microsoft Entra ID SSO** with MFA and restrict access to a dedicated `GRP-AI-FinSummarize-Users` security group (no local username/password logins permitted).
3. **Operational (Mandatory):** Configure Data Loss Prevention (DLP) rules blocking uploads containing Social Security Numbers, bank account numbers, or Material Non-Public Information (MNPI).
4. **Governance (Mandatory):** Mandate **Human-in-the-Loop (HITL)** verification of all financial figures against source documents before inclusion in board or external reports.
