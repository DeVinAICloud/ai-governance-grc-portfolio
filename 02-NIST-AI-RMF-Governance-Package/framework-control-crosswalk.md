# Multi-Framework AI Control Crosswalk (NIST AI RMF 1.0 • NIST SP 800-53 Rev. 5 • ISO/IEC 42001)

**Author:** Devin Sanford, AI Governance, Risk & Compliance (GRC) Analyst  
**Purpose:** Harmonize AI governance requirements with existing federal/enterprise security controls to eliminate duplicate audit testing, streamline evidence collection, and establish a unified compliance baseline.

---

## 1. Crosswalk Architecture & Audit Methodology
Organizations operating under **NIST SP 800-53 Rev. 5** or **DISA STIG** baselines do not need to build an isolated compliance program from scratch for artificial intelligence. This crosswalk maps **NIST AI Risk Management Framework (AI RMF 1.0)** functions directly to established **NIST SP 800-53 Rev. 5** controls, **ISO/IEC 42001 (AIMS)** clauses, and **OWASP Top 10 for LLMs** mitigations—enabling IT Audit and GRC teams to test once and comply across multiple standards.

---

## 2. Integrated Control Mapping Matrix

| NIST AI RMF 1.0 Subcategory | AI Governance Objective | NIST SP 800-53 Rev. 5 Control | ISO/IEC 42001 Clause | OWASP Top 10 for LLMs | Audit Artifact / Evidence Required |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GOVERN 1.1 – 1.2**<br>*(Legal & Regulatory Alignment)* | Establish AI policies aligned with legal, regulatory (EU AI Act), and organizational risk appetite. | **PL-1** (Policy and Procedures)<br>**PM-1** (Information Security Program Plan) | **Clause 5.2** (AI Policy)<br>**Clause 4.2** (Interested Parties) | N/A (Governance) | Approved *Enterprise GenAI Acceptable Use Policy*; AI Governance Charter. |
| **GOVERN 2.1 – 2.2**<br>*(Accountability & Roles)* | Define clear roles, responsibilities, and escalation paths for AI system owners and reviewers. | **PM-2** (Senior Agency Information Security Officer)<br>**PS-2** (Position Risk Designation) | **Clause 5.3** (Organizational Roles & Responsibilities) | N/A (Governance) | RACI Matrix; *Executive Approval Memo* sign-offs; role-based training logs. |
| **GOVERN 6.1 – 6.2**<br>*(Third-Party AI Risk)* | Govern third-party AI vendors, API sub-processors, and foundation model training boundaries. | **SA-9** (External System Services)<br>**SR-3** (Supply Chain Controls) | **Clause 8.4** (Control of Externally Provided Processes) | **LLM05** (Supply Chain Vulnerabilities) | *Vendor Due Diligence Checklist*; Zero-Data-Retention (ZDR) DPA; SOC 2 Type II report. |
| **MAP 1.1 – 1.5**<br>*(Context & Risk Tolerance)* | Document intended business purpose, deployment context, data sensitivity, and risk impact tiers. | **RA-2** (Security Categorization)<br>**PL-2** (System Security Plans) | **Clause 6.1.2** (AI Risk Assessment)<br>**Clause 8.2** (AI Risk Assessment) | **LLM06** (Sensitive Information Disclosure) | System Intake Form; Data Flow Diagram; EU AI Act Risk Tier Classification. |
| **MAP 2.3**<br>*(AI Threat & Vulnerability ID)* | Identify AI-specific threats including prompt injection, model inversion, and training data poisoning. | **RA-3** (Risk Assessment)<br>**SA-11** (Developer Testing and Evaluation) | **Clause 6.1.2** (AI Risk Identification) | **LLM01** (Prompt Injection)<br>**LLM03** (Training Data Poisoning) | AI Threat Model; *Enterprise AI Risk Register* entries; red-team test reports. |
| **MEASURE 2.5 – 2.7**<br>*(Trustworthiness, Security & Resilience)* | Validate accuracy, robustness against adversarial inputs, and output sanitization before deployment. | **CA-2** (Control Assessments)<br>**SI-10** (Information Input Validation) | **Clause 9.1** (Monitoring, Measurement, Analysis) | **LLM02** (Insecure Output Handling)<br>**LLM09** (Overreliance / Hallucination) | UAT Accuracy & Hallucination Benchmark Results; input/output guardrail configs. |
| **MEASURE 4.1**<br>*(Continuous Monitoring & Logging)* | Continuously monitor AI telemetry, drift, anomalous prompt patterns, and user activity in SIEM. | **AU-2** (Event Logging)<br>**AU-6** (Audit Record Review)<br>**SI-4** (System Monitoring) | **Clause 9.1** (Performance Evaluation) | **LLM04** (Model Denial of Service) | SIEM JSON log ingestion rules; quarterly drift and anomaly review tickets. |
| **MANAGE 1.3 – 2.4**<br>*(Risk Treatment & Incident Response)* | Execute risk treatment plans, enforce Human-in-the-Loop (HITL), and establish AI kill-switch/rollback procedures. | **IR-4** (Incident Handling)<br>**CP-10** (System Recovery and Reconstitution) | **Clause 6.1.3** (AI Risk Treatment)<br>**Clause 10.2** (Nonconformity & Corrective Action) | **LLM08** (Excessive Agency) | Documented HITL SOP; AI Incident Response Playbook; API key revocation runbook. |

---

## 3. Key Audit Takeaways for Controls Testing
1. **800-53 Inheritance:** Roughly **65%** of foundational AI infrastructure controls (IAM/SSO, encryption at rest/transit, SIEM logging, vendor SLA enforcement) inherit directly from existing NIST SP 800-53 Rev. 5 controls (`AC-2`, `SC-8`, `SC-28`, `AU-6`, `SA-9`).
2. **Net-New AI Testing Scope:** IT Auditors should focus net-new testing effort on the remaining **35%** unique to generative models: **Zero-Data-Retention (ZDR) verification**, **indirect prompt injection filtering (`LLM01`)**, **output citation grounding (`LLM09`)**, and **Human-in-the-Loop (HITL) enforcement (`LLM08`)**.
