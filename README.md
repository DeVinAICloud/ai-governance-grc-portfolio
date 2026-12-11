# ai-governance-grc-portfolio
AI Governance, Risk &amp; Compliance portfolio demonstrating enterprise AI vendor risk assessments, security controls, NIST framework alignment, and AI governance policies.

# 🛡️ AI Governance, Risk & Compliance (GRC) Portfolio

**Author:** Devin Sanford | Buffalo, NY  
**Credentials:** CompTIA SecAI+ | CompTIA Security+ (DoD 8140 / IAT Level II) | ISACA AI Auditing  
**LinkedIn:** [linkedin.com/in/devsanford](https://linkedin.com/in/devsanford)

---

## 📌 Executive Overview
This repository demonstrates practical, audit-ready **AI Governance, Risk & Compliance (GRC)**, **Third-Party Risk Management (TPRM)**, and **IT Audit** artifacts. Rather than theoretical code scripts, these deliverables reflect real-world enterprise risk workflows—translating regulatory and security frameworks (**NIST AI RMF 1.0**, **NIST SP 800-53 Rev. 5**, **ISO/IEC 42001**, **EU AI Act**, and **OWASP Top 10 for LLMs**) into defensible control mappings, vendor due-diligence assessments, and executive decision memos.

---

## 🏗️ Enterprise AI Governance & TPRM Architecture

```mermaid
flowchart TD
    A[Business Unit Requests Third-Party AI Tool] --> B{Phase 1: TPRM Intake & Triage}
    B -->|Data Classification & Use Case| C[Vendor Due Diligence Checklist]
    C --> D[Control & Threat Mapping: NIST AI RMF + OWASP LLM + 800-53]
    D --> E{Residual Risk Assessment}
    E -->|High Risk / Unmitigated| F[Reject or Require Contractual/Technical Remediation]
    F -->|ZDR + Entra ID SSO + HITL Applied| G[Residual Risk Reduced: High ➔ Low-Moderate]
    E -->|Low-Moderate Risk| G
    G --> H[Executive Approval Memo & CISO/Risk Committee Sign-Off]
    H --> I[Continuous Monitoring & AI Risk Register Tracking]
