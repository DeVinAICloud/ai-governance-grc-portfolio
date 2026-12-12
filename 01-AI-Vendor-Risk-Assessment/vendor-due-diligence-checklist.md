# Third-Party AI Vendor Due Diligence Checklist & Risk Scorecard

**Vendor / Product Evaluated:** FinSummarize AI (Enterprise Financial Document Summarization SaaS)  
**Business Sponsor:** Corporate Finance & Treasury Operations  
**Assessor:** DeVin Sanford, AI GRC & Security Analyst  
**Assessment Type:** Simulated Third-Party AI Vendor Risk Assessment  
**Frameworks Applied:** NIST AI Risk Management Framework (AI RMF 1.0), NIST SP 800-53 Rev. 5, OWASP Top 10 for LLM Applications  
**Assessment Recommendation:** Conditional Approval Recommended  
**Inherent Risk:** High  
**Projected Residual Risk:** Low-Moderate, subject to validation  
**Production Status:** Pending closure of mandatory remediation conditions

> **Portfolio Disclaimer:** FinSummarize AI is a fictional vendor. This document represents a simulated third-party risk assessment developed for educational and professional portfolio purposes. Vendor evidence, assessment findings, and testing results are illustrative and do not represent an actual vendor engagement.

---

## 1. Use Case & Data Classification Intake

| Intake Attribute | Assessment Finding | Risk Impact |
| :--- | :--- | :--- |
| **Intended Business Purpose** | Summarize quarterly earnings transcripts, vendor contracts, and internal financial variance reports. | Medium |
| **Data Classification** | Confidential Internal Financial Data. PCI-DSS data, HIPAA-regulated information, and customer PII are prohibited during Phase 1. | High |
| **Deployment Architecture** | Vendor-hosted, multi-tenant SaaS application using foundational LLM APIs over encrypted connections. | High |
| **Autonomy Level** | Decision-support only. Outputs require human analyst review before executive, board, or external distribution. | Low |

### Assessment Scope

The assessment evaluates the vendor's security, privacy, operational, and AI-specific controls in relation to the proposed financial document summarization use case.

The initial deployment is limited to internal financial analysis. The application is not authorized to make autonomous financial decisions, execute transactions, or distribute generated content without human review.

The exclusion of PCI-DSS data, HIPAA-regulated information, and customer PII is a defined Phase 1 restriction and must be enforced through organizational policy and technical safeguards.

## 2. Risk Rating Methodology

Risk ratings are based on the potential business impact and likelihood of a control failure.

- **Inherent Risk:** The level of exposure before considering vendor safeguards or mitigating controls.
- **Residual Risk:** The remaining exposure after applicable controls and remediation measures are implemented and validated.
- **Projected Residual Risk:** An estimated risk level based on proposed or reported controls that have not yet been fully validated.

| Rating | Definition |
| :--- | :--- |
| **High** | Significant potential impact involving confidential data exposure, unauthorized access, regulatory obligations, or material business disruption. |
| **Medium** | Meaningful operational, security, or compliance exposure requiring documented mitigation and monitoring. |
| **Low** | Limited exposure where implemented controls are considered sufficient for the defined use case. |

Residual risk ratings are preliminary until supporting evidence is reviewed, technical configurations are validated, and mandatory remediation conditions are closed.

## 3. Technical & Governance Due Diligence Scorecard

| Domain | Control Question / Requirement | Vendor Evidence Provided | Assessment Status | Control Mapping |
| :--- | :--- | :--- | :---: | :--- |
| **1. Data Privacy & Model Training** | Does the vendor contractually guarantee that customer prompts and uploaded documents are excluded from foundational model training? | The original Master Services Agreement (MSA) lacked an explicit opt-out. A Zero-Data-Retention (ZDR) and no-training addendum is proposed as remediation. Contract execution and downstream subprocessor coverage remain required. | Remediation Pending | NIST AI RMF GOVERN; NIST 800-53 SA-9 |
| **2. Data Retention & Encryption** | Is data encrypted in transit and at rest, with documented retention and deletion requirements? | Vendor-provided SOC 2 Type II report identifies AES-256 encryption at rest and TLS 1.3 in transit. Vendor states that ZDR configuration disables inference-log retention. Report scope, retention exceptions, backup handling, and downstream subprocessor practices require validation. | Evidence Review Required | NIST 800-53 SC-8, SC-28 |
| **3. Identity & Access Control** | Does the platform support enterprise SSO, MFA enforcement, and role-based access controls? | Vendor reports support for Microsoft Entra ID SSO, SAML/OIDC integration, SCIM provisioning, conditional access, and RBAC. Enforcement of organizational access requirements must be verified before production. | Configuration Validation Pending | NIST 800-53 AC-2, IA-2 |
| **4. Prompt Injection & Output Security** | Are safeguards implemented against malicious instructions embedded in uploaded documents and unsafe generated outputs? | Vendor reports a dual-layer input classifier and sanitization of active hyperlinks and scripts. These controls provide defense-in-depth but do not independently establish protection against indirect prompt injection, sensitive data disclosure, or unauthorized actions. Additional security testing is required. | Validation Required | OWASP LLM01, LLM02; NIST AI RMF MEASURE |
| **5. Subprocessor Transparency** | Are downstream LLM API providers and cloud subprocessors disclosed, with contractual notification of changes? | Vendor identifies AWS US-East and an enterprise LLM API provider. A 30-day subprocessor change-notification requirement is reportedly included in the proposed agreement. Contractual coverage, downstream data-handling practices, and retention obligations require confirmation. | Evidence Review Required | NIST 800-53 SR-3, SR-6 |
| **6. Audit Logging & Monitoring** | Are user activity, document uploads, administrative changes, and security-relevant events logged and exportable to the enterprise SIEM? | Vendor reports immutable JSON audit logs exportable through an API to Splunk or Microsoft Sentinel, with one-year retention. Event coverage, log integrity protections, access restrictions, and monitoring capabilities require validation. | Validation Required | NIST 800-53 AU-2, AU-6; NIST AI RMF MEASURE |
| **7. Hallucination & Accuracy Controls** | Does the platform provide source references that allow analysts to verify generated summaries against original documents? | Paragraph-level citation anchors were reportedly verified during simulated UAT sandbox testing. These support source traceability but do not eliminate hallucinations, incorrect calculations, or inaccurate financial statements. Human verification remains mandatory. | Control Design Reported; Effectiveness Validation Required | OWASP LLM09; NIST AI RMF MEASURE |

### Assessment Notes

Vendor-provided documentation and statements are treated as evidence requiring review rather than automatic proof of control effectiveness.

Where applicable, validation should include review of independent audit reports, contractual commitments, technical configuration evidence, security testing results, and documented operational procedures.

A control marked as passing or supported does not independently establish that the vendor is compliant with an entire framework.

## 4. Remediation Conditions Required Prior to Production Go-Live

The following conditions are mandatory before production deployment.

### 1. Contractual — ZDR & No-Training Agreement

**Requirement:** Execute a Zero-Data-Retention and No-Training Data Processing Addendum (DPA).

The agreement must:

- Prohibit vendor and downstream subprocessor use of enterprise prompts and uploaded documents for foundational model training.
- Define retention and deletion requirements for prompts, documents, inference logs, backups, and associated metadata.
- Identify any retention exceptions and their justification.
- Establish applicable data-processing obligations for all downstream subprocessors.
- Define notification and remediation requirements for changes to data handling practices.

**Evidence Required for Closure:** Executed agreement, applicable subprocessor terms, and documented confirmation of retention and deletion obligations.

### 2. Technical — Identity & Access Management

**Requirement:** Enforce Microsoft Entra ID SSO and organizational access controls.

The implementation must:

- Require enterprise SSO for all authorized users.
- Enforce MFA through organizational identity policies.
- Restrict application access to the dedicated `GRP-AI-FinSummarize-Users` security group.
- Disable local username/password authentication where supported.
- Apply role-based access restrictions and appropriate provisioning/deprovisioning procedures.

**Evidence Required for Closure:** Identity configuration evidence, MFA enforcement settings, security-group membership, and confirmation that local authentication is disabled.

### 3. Operational — Data Loss Prevention

**Requirement:** Implement DLP controls to prevent prohibited or sensitive information from being uploaded to the application.

Initial restrictions must include:

- Social Security Numbers (SSNs).
- Bank account numbers.
- Material Non-Public Information (MNPI), consistent with organizational data-handling requirements.

DLP rules should be tested using representative sample data. An exception process must be documented for authorized business needs.

**Evidence Required for Closure:** DLP configuration, test results, documented exception procedures, and confirmation of enforcement at the application upload boundary or an appropriate organizational control point.

### 4. Governance — Human-in-the-Loop Review

**Requirement:** Require human verification of AI-generated financial content before executive, board, or external distribution.

The review process must:

- Require analysts to compare material financial figures against original source documents.
- Verify calculations, dates, financial values, and contextual statements.
- Identify and correct unsupported or inaccurate AI-generated claims.
- Document reviewer accountability before distribution.
- Prohibit autonomous approval or distribution of generated financial summaries.

**Evidence Required for Closure:** Documented review procedure, assigned review responsibilities, and a defined process for recording verification and corrections.

## 5. Risk Ownership & Approval Responsibilities

Risk ownership is distributed across business, security, privacy, and governance stakeholders.

| Role | Responsibility |
| :--- | :--- |
| **Business Sponsor** | Confirms business need, intended use, data classification, and acceptance of operational limitations. |
| **Information Security** | Reviews technical safeguards, access controls, security testing evidence, and remediation activities. |
| **Privacy / Legal** | Reviews data-processing agreements, retention obligations, privacy requirements, and subprocessor commitments. |
| **AI Governance / Risk** | Evaluates AI-specific risks, assessment findings, oversight requirements, and ongoing monitoring expectations. |
| **Risk Acceptance Authority** | Reviews validated residual risk and formally authorizes production deployment. |

### Final Risk Disposition

**Recommendation: Conditional Approval Recommended**

FinSummarize AI may be considered for a limited internal pilot following satisfactory review of vendor evidence and closure of the mandatory contractual, technical, operational, and governance conditions.

Production deployment is not approved at this assessment stage.

The projected residual risk of Low-Moderate is contingent upon successful remediation and validation. If required controls cannot be implemented or validated, the risk assessment must be updated and escalated to the designated risk acceptance authority.

No production deployment should occur until mandatory conditions are documented as complete and the authorized risk acceptance authority formally accepts the remaining residual risk.

---

**Assessment Classification:** Simulated Portfolio Work Product  
**Document Purpose:** Demonstration of AI vendor due diligence, third-party risk assessment, security control evaluation, and AI governance practices.
