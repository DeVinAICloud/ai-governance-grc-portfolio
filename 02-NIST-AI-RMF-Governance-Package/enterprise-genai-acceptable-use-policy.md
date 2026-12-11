# Enterprise Generative AI Acceptable Use Policy (AUP)

**Document ID:** POL-SEC-AI-001 | **Version:** 1.0  
**Owner:** Information Security & AI Governance Committee  
**Author:** Devin Sanford, AI Governance, Risk & Compliance (GRC) Analyst  
**Applicable Frameworks:** NIST AI RMF 1.0 (GOVERN 1.1), NIST SP 800-53 Rev. 5 (PL-1, AC-20), ISO/IEC 42001 (Clause 5.2)

---

## 1. Purpose & Scope
This policy establishes mandatory security, privacy, and compliance guardrails for the use of Generative Artificial Intelligence (GenAI) tools across the enterprise. It applies to **all employees, contractors, interns, and third-party personnel** accessing company systems, networks, or corporate data.

---

## 2. Approved vs. Prohibited AI Tools

| Tool Category | Governance Status | Access Requirements & Conditions |
| :--- | :---: | :--- |
| **Enterprise-Approved GenAI Platforms**<br>*(e.g., Enterprise Copilot, approved SaaS with ZDR + Entra ID SSO)* | **APPROVED** | Must authenticate via corporate Single Sign-On (SSO); subject to DLP monitoring and data classification rules in Section 3. |
| **Public / Consumer GenAI Tools**<br>*(e.g., free personal ChatGPT, Claude, Gemini, public image/code generators)* | **RESTRICTED** | Permitted **only** for public, non-confidential brainstorming or generic coding syntax. **Zero** corporate data, internal documents, or proprietary code permitted. |
| **Unvetted Third-Party AI Plugins & Browser Extensions** | **PROHIBITED** | Strictly prohibited from connecting to corporate email, cloud storage, or SaaS APIs without formal TPRM and CISO approval. |

---

## 3. Data Classification & Prompting Boundaries

| Data Classification Level | Examples | Enterprise-Approved AI (with ZDR) | Public / Consumer AI Tools |
| :--- | :--- | :---: | :---: |
| **Public** | Published marketing copy, public press releases, open-source documentation | ✅ Permitted | ✅ Permitted |
| **Internal** | Generic SOP drafts, non-sensitive meeting agendas, general workflow templates | ✅ Permitted | ❌ **Prohibited** |
| **Confidential** | Financial variance reports, vendor contracts, internal source code, strategic plans | ⚠️ **Permitted Only in Explicitly Approved Tools** | ❌ **Prohibited** |
| **Restricted / Regulated** | Customer PII, SSNs, PCI-DSS cardholder data, HIPAA PHI, MNPI, DoD CUI / ITAR data | ❌ **Strictly Prohibited** *(unless explicitly authorized in isolated FedRAMP/GovCloud enclave)* | ❌ **Strictly Prohibited** |

---

## 4. Mandatory Operational & Security Rules
1. **No Model Training on Enterprise Data:** Personnel shall never upload corporate data into any AI service that retains prompts for foundational model training or lacks an executed **Zero-Data-Retention (ZDR)** agreement.
2. **Human-in-the-Loop (HITL) Verification:** GenAI outputs are assistive drafts only. Personnel remain **100% accountable** for verifying factual accuracy, financial calculations, legal citations, and software code security prior to external distribution or production deployment.
3. **Intellectual Property & Disclosure:** AI-generated content used in external client deliverables, regulatory filings, or software releases must undergo standard peer review and comply with corporate IP and licensing guidelines.
4. **Incident Reporting:** Suspected accidental exposure of Confidential or Restricted data to an unapproved AI tool must be reported immediately to the **Security Operations Center (SOC)** as a data-leakage security incident (`NIST SP 800-53 IR-4`).

---

## 5. Compliance & Enforcement
* **Technical Enforcement:** Enterprise Data Loss Prevention (DLP), Cloud Access Security Broker (CASB), and DNS web-filtering controls actively monitor and block unauthorized file uploads to unapproved GenAI domains.
* **Policy Violations:** Violations of this policy may result in revocation of AI tool access and disciplinary action in accordance with the Corporate Code of Conduct.
