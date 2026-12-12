# Executive Approval Memo: FinSummarize AI Vendor Risk Assessment

**To:** Corporate Finance & Treasury Leadership  
**From:** AI Governance & Information Security Risk Assessment  
**Subject:** Conditional Approval Recommendation — FinSummarize AI  
**Assessment Type:** Simulated Third-Party AI Vendor Risk Assessment  
**Date:** December 2026  
**Vendor:** FinSummarize AI  
**Business Function:** Corporate Finance & Treasury Operations

---

## 1. Executive Summary

This memo presents the findings and risk recommendation for the proposed adoption of FinSummarize AI, a fictional enterprise financial document summarization SaaS platform.

The proposed solution would assist Corporate Finance & Treasury Operations with summarizing quarterly earnings transcripts, vendor contracts, and internal financial variance reports. The intended use is limited to internal decision-support activities. AI-generated outputs must be reviewed by qualified personnel before executive, board, or external distribution.

The assessment identified several security, privacy, third-party, and AI-specific risks associated with the vendor-hosted, multi-tenant architecture and its use of foundational large language models.

**Assessment Recommendation:** Conditional Approval Recommended

**Inherent Risk:** High

**Projected Residual Risk:** Low-Moderate, subject to validation

**Production Status:** Pending closure of mandatory remediation conditions

The projected residual risk assumes that the required contractual, technical, operational, and governance safeguards are implemented and validated. These conditions have not yet been established as complete. Production deployment is therefore not approved at this assessment stage.

## 2. Business Justification & Proposed Use

FinSummarize AI is being evaluated to improve the efficiency of financial document review and summarization.

The proposed Phase 1 use case includes:

- Summarization of quarterly earnings transcripts.
- Review and summarization of vendor contracts.
- Analysis of internal financial variance reports.
- Generation of source-referenced summaries for analyst review.

The initial deployment must remain restricted to internal decision support.

The following restrictions apply:

- No PCI-DSS data, HIPAA-regulated information, or customer PII may be uploaded during Phase 1.
- Material Non-Public Information (MNPI) must be subject to the organization's approved data-handling and DLP requirements.
- The platform may not autonomously approve financial decisions, execute transactions, or distribute generated reports.
- Human verification of financial figures and material statements is mandatory before external or board distribution.

## 3. Key Risk Findings

The assessment identified seven primary due-diligence domains.

| Risk Domain | Inherent Risk | Key Finding | Required Action |
|---|---|---|---|
| Data Privacy & Model Training | High | Original MSA lacked explicit no-training and retention protections. | Execute ZDR and No-Training DPA covering downstream subprocessors. |
| Data Retention & Encryption | High | Vendor reports encryption and ZDR capabilities; scope and retention exceptions require evidence review. | Validate audit report scope, deletion obligations, backups, and subprocessor practices. |
| Identity & Access Management | High | Entra ID SSO, SCIM, and conditional access are reportedly supported. | Validate SSO enforcement, MFA, access restrictions, and disabled local authentication. |
| Prompt Injection & Output Security | High | Vendor reports input classification and output sanitization, but effectiveness against indirect prompt injection remains unverified. | Conduct security testing against malicious document instructions and unauthorized actions. |
| Subprocessor Transparency | Medium-High | Cloud and LLM subprocessors are identified; contractual coverage requires confirmation. | Validate subprocessor agreements, data handling, and notification requirements. |
| Audit Logging & Monitoring | Medium | Vendor reports SIEM-exportable audit logs with one-year retention. | Validate event coverage, integrity protections, access restrictions, and monitoring. |
| Hallucination & Accuracy | Medium-High | Source citation anchors reportedly support traceability but do not guarantee output accuracy. | Require human verification of material financial information. |

These findings are based on the simulated vendor evidence and assessment scenario. Reported vendor capabilities should not be treated as independently validated controls.

## 4. Risk Treatment & Projected Residual Risk

The assessment identified four mandatory remediation areas required to reduce the proposed deployment's exposure.

| Risk Area | Proposed Mitigation | Expected Risk Reduction |
|---|---|---|
| Data Leakage & Model Training | Executed ZDR and No-Training DPA covering the vendor and downstream subprocessors. | Reduces exposure associated with unauthorized retention and secondary use of enterprise data. |
| Unauthorized Access | Enforced Entra ID SSO, MFA, RBAC, and restricted security-group membership. | Reduces unauthorized account access and excessive application permissions. |
| Sensitive Data Exposure | DLP restrictions for prohibited information and defined data classification requirements. | Reduces the likelihood of uploading restricted or unauthorized data. |
| Financial Inaccuracy & AI Manipulation | Human review, source verification, and additional prompt-injection security testing. | Reduces reliance on unsupported AI-generated claims and limits exposure to malicious document instructions. |

**Projected Residual Risk: Low-Moderate, subject to validation.**

This is a preliminary projection, not a confirmed post-remediation rating. The final residual risk must be reassessed after the required safeguards are implemented, supporting evidence is reviewed, and control effectiveness is evaluated.

If remediation is incomplete or controls do not perform as expected, the residual risk rating must be revised accordingly.

## 5. Mandatory Conditions Before Production Go-Live

The following conditions must be satisfied before production deployment can be authorized.

**1. Contractual — ZDR & No-Training Agreement**

Execute a Data Processing Addendum prohibiting the vendor and downstream LLM subprocessors from using enterprise prompts and uploaded documents for model training. Define retention, deletion, backup, and exception requirements.

**2. Technical — Identity & Access Management**

Enforce Microsoft Entra ID SSO with MFA, restrict application access to the dedicated `GRP-AI-FinSummarize-Users` security group, implement appropriate RBAC, and disable local authentication where supported.

**3. Operational — Data Loss Prevention**

Implement and test DLP controls that block prohibited uploads, including Social Security Numbers, bank account numbers, and unauthorized MNPI. Document exception handling and enforcement procedures.

**4. Governance — Human-in-the-Loop Verification**

Require analysts to verify financial figures, calculations, and material statements against original source documents before board or external distribution. Document reviewer responsibilities and approval procedures.

Completion of each condition must be supported by documented evidence and reviewed by the appropriate control owner.

## 6. Governance, Ownership & Risk Acceptance

The following stakeholders should participate in remediation and final approval:

| Stakeholder | Accountability |
|---|---|
| Corporate Finance & Treasury | Confirms business requirements, intended use, and operational limitations. |
| Information Security | Validates security safeguards, identity controls, DLP, and technical testing. |
| Privacy & Legal | Reviews the DPA, retention obligations, and downstream subprocessor commitments. |
| AI Governance / Risk | Reviews AI-specific risks, assessment findings, and oversight requirements. |
| Designated Risk Acceptance Authority | Reviews validated residual risk and formally authorizes production deployment. |

No production deployment should occur solely on the basis of vendor assurances or completion of a checklist. The designated risk acceptance authority must review the final assessment and formally accept the remaining residual risk.

## 7. Final Recommendation

**Recommendation: CONDITIONAL APPROVAL RECOMMENDED**

FinSummarize AI may be considered for a limited internal pilot once the applicable evidence has been reviewed and mandatory conditions have been satisfied.

**Production Status: Pending closure of mandatory remediation conditions.**

**Projected Residual Risk: Low-Moderate, subject to validation.**

Production deployment remains unauthorized until all mandatory remediation conditions are documented as complete, the residual risk assessment is updated, and the designated risk acceptance authority provides formal approval.

If the vendor cannot satisfy the contractual, technical, operational, or governance requirements, deployment should be deferred and the outstanding risks escalated for further review.

---

**Portfolio Disclaimer:** This executive approval memo is a simulated professional work product developed for educational and portfolio purposes. FinSummarize AI, the vendor evidence, business scenario, and assessment findings are fictional and do not represent an actual vendor engagement or organizational approval.
