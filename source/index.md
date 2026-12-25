---
title: "Home"
description: "Open, vendor-neutral AI security wiki: governance, risk, security controls, agentic AI standards, vendor evaluation, regional compliance and {{n:tests}} test cases."
nav_order: 1
document_type: Enterprise AI Security Reference Architecture and Governance Wiki
version: 2.72
status: Published
author: Nachiket Sathaye
coauthors: Ankush Jain
owner: AI Security Program
custodian: Security Architecture Team
review_cycle: Quarterly
approval_authority: AI Governance Committee
last_updated: 2026-12-25
---

# AI Security Wiki Home

> **Document Type:** Enterprise AI Security Reference Architecture and Governance Wiki  
> **Version:** 2.72  
> **Status:** Published  
> **Original Author:** Nachiket Sathaye ([about the author](#22-about-the-author))  
> **Co-Author:** Ankush Jain ([about the co-author](#23-about-the-co-author))  
> **Intended Use:** Public, vendor-neutral reference and template set for AI security governance, engineering, risk management, assurance, audit, compliance, and vendor evaluation.  
> **Source Repository:** [github.com/nachi065/AI-Security-Wiki](https://github.com/nachi065/AI-Security-Wiki): the Markdown source, the change history, issues and pull requests. See [Contributing](https://github.com/nachi065/AI-Security-Wiki/blob/main/CONTRIBUTING.md) to suggest a change.

<!-- latest-updates -->

## 1. Purpose

The AI Security Wiki is a reference for securing AI adoption across an enterprise. It covers AI governance, AI risk management, secure engineering, operational monitoring, vendor evaluation, and assurance, in pages that can be reused as templates and that say what audit evidence each activity should produce.

The wiki helps teams answer five practical questions:

1. Can this AI use case be safely adopted?
2. What risks, controls, and approvals are required?
3. Which engineering standards apply to the implementation?
4. How will security, privacy, sovereignty, and compliance requirements be evidenced?
5. How will the AI capability be monitored, tested, audited, and improved over time?

New to the subject? Start with [Foundations: AI Security vs. Security of AI](00_Foundations/index.md), the research paper that explains the concepts and sources behind the standards, templates, and test cases in the rest of the wiki.

### How this wiki relates to other frameworks

This wiki is the implementation layer: control objectives, evidence, audit procedures and test cases that turn AI governance requirements into something a team can build, test and audit. It works alongside the catalogues and standards that say what to worry about and what the law expects, and does not replace them.

| If you need to... | Start with | Then use this wiki for |
|---|---|---|
| Build a financial-services AI risk catalogue | FINOS AI Governance Framework | Controls, evidence and tests per risk, through the [FINOS crosswalk](23_Framework_Crosswalks/01_FINOS_AIGF_Crosswalk.md) |
| Set up a first, short AI governance baseline | AI Baseline Control Framework (AI BCF) | Control objectives, evidence and tests, through the [AI BCF crosswalk](23_Framework_Crosswalks/02_AI_BCF_Crosswalk.md) |
| Structure a management system | ISO/IEC 42001 with ISO/IEC 27001 | Technical control objectives and test criteria, through the [ISO/IEC 42001](23_Framework_Crosswalks/05_ISO_IEC_42001_Crosswalk.md) and [ISO/IEC 27001](23_Framework_Crosswalks/08_ISO_IEC_27001_Crosswalk.md) crosswalks |
| Extend an existing security programme to AI | NIST CSF, CIS Controls or SOC 2 | The AI control objectives under each category, control or criterion, through the [NIST CSF](23_Framework_Crosswalks/09_NIST_CSF_Crosswalk.md), [CIS Controls](23_Framework_Crosswalks/10_CIS_Controls_Crosswalk.md) and [SOC 2](23_Framework_Crosswalks/11_SOC_2_Crosswalk.md) crosswalks |
| Keep AI systems in a payment environment secure | PCI DSS v4.0.1 and the PCI SSC supplement Security Considerations for AI Systems | Controls and tests for each requirement and theme the supplement applies to AI, and a scoping checklist, through the [PCI DSS AI Crosswalk](23_Framework_Crosswalks/21_PCI_DSS_AI_Crosswalk.md) |
| Run a secure software development lifecycle | NIST SSDF (SP 800-218) and, for generative AI, SP 800-218A | AI-specific controls, code and tests per practice, through the [NIST SSDF Crosswalk](23_Framework_Crosswalks/20_NIST_SSDF_Crosswalk.md) |
| Prepare for an AI security audit in India | CERT-In AI Security Auditing Guidelines v1.0 | The controls, evidence and tests behind each of the nine audit domains, and how the four risk tiers map onto the wiki's tiering form, through the [CERT-In crosswalk](23_Framework_Crosswalks/22_CERT_In_AI_Security_Auditing_Guidelines_Crosswalk.md) |
| Compare privacy duties across jurisdictions | GDPR, CCPA, Quebec Law 25, Singapore PDPA and the GCC data protection laws | Controls per theme, through the [Privacy Law Crosswalk](23_Framework_Crosswalks/13_Privacy_Law_Crosswalk.md) |
| Structure risk language and a programme | NIST AI RMF | Engineering controls, evidence and scoring |
| Define attack classes for testing | OWASP lists, MITRE ATLAS, NIST AI 100-2 | The {{n:tests}}-case test library, and the [NIST AI 100-2 Crosswalk](23_Framework_Crosswalks/14_NIST_AI_100_2_Crosswalk.md) |
| Meet regional legal duties | The primary legal texts | The [Regional AI Regulatory Hub](11_GCC_AI_Compliance/index.md) sections |
| Decide which risks apply to a use case | n/a | The [use-case risk triage](02_Risk_Management/02F_AI_Use_Case_Risk_Triage.md) |

The FINOS AI Governance Framework is published by FINOS under CC BY 4.0. This wiki cites its identifiers for traceability and does not reproduce its text.

## 2. Mission Statement

Establish a secure, governed, sovereign, and auditable approach to AI adoption by giving business, technology, cybersecurity, governance, compliance, audit, and vendor evaluation teams a common operating reference.

The aim is to let teams adopt AI while reducing the risk of data leakage, prompt injection, model misuse, insecure agent actions, third-party exposure, regulatory non-compliance, and operational blind spots.

## 3. Strategic Objectives

| Objective | Description |
|---|---|
| Protect Enterprise Data | Prevent unauthorized disclosure of confidential, regulated, operational, customer, and sensitive business information to AI systems. |
| Secure AI Systems | Ensure AI-enabled applications, copilots, agents, models, connectors, APIs, and data pipelines are resilient against relevant threats. |
| Enable Responsible Innovation | Provide practical guardrails that allow teams to adopt AI safely without unnecessary friction. |
| Support Sovereignty and Compliance | Align AI initiatives with UAE data residency, regulatory, privacy, governance, and sector-specific requirements. |
| Standardize AI Risk Decisions | Use a consistent risk assessment, control selection, treatment, exception, and approval process. |
| Improve Audit Readiness | Maintain clear ownership, evidence, control status, test results, and version history for internal and external assurance. |
| Strengthen Vendor Governance | Evaluate AI vendors consistently across security, data handling, model risk, compliance, and operational assurance criteria. |
| Improve Operational Visibility | Establish monitoring, logging, detection, response, and continuous improvement expectations for AI services. |

## 4. Audience

This wiki is intended for the following personas:

| Persona | Primary Need |
|---|---|
| Executive Management | Understand decision points, governance obligations, risk posture, and assurance outcomes. |
| AI Product Owners | Understand required approvals, control gates, risk treatment, and release readiness. |
| AI Product Developers | Implement secure AI applications, integrations, prompts, RAG patterns, agents, APIs, and data flows. |
| AI Security Researchers | Monitor AI threats, evaluate emerging risks, and improve controls. |
| AI Red Teamers | Test AI systems for prompt injection, data leakage, misuse, unsafe tool use, and model abuse. |
| Security Architecture | Define control requirements, review designs, approve exceptions, and maintain standards. |
| Security Engineering | Implement preventive, detective, and responsive controls across the AI lifecycle. |
| SOC and Incident Response | Monitor AI systems, investigate alerts, and respond to AI-related incidents. |
| Vendor Evaluation Teams | Assess supplier capabilities, risks, evidence, contractual controls, and proof-of-concept results. |
| GRC and Compliance | Map AI controls to governance, regulatory, privacy, and assurance requirements. |
| Teams Building, Selling or Auditing AI in the GCC | Find the regional instruments that apply, with role guides and fill-in templates. |
| Teams Building, Selling or Auditing AI under EU Rules | Find the AI Act, GDPR and related instruments that apply, with role guides and fill-in templates. |
| Teams Building, Selling or Auditing AI in Other Jurisdictions | Find the national instruments that apply in Australia, Brazil, Canada, China, Hong Kong, India, Japan, Singapore, South Korea, the UK and the US, with a role guide and region-specific templates. |
| Internal Audit | Validate control operation, evidence quality, decision traceability, and governance effectiveness. |

## 5. Wiki Design Principles

The wiki follows eight principles:

- Risk-first: every AI activity starts with a risk, impact, and data sensitivity assessment.
- Control-first: requirements are expressed as reusable control objectives before being mapped to tools or vendors.
- Lifecycle-first: controls apply from discovery through retirement, not only at deployment.
- Persona-friendly: each user group has a clear starting point and operational playbook.
- Vendor-neutral: controls and evaluation criteria are written independently of any product or supplier.
- Sovereignty-aware: architecture and vendor decisions consider UAE residency, jurisdiction, and regulatory expectations.
- Evidence-driven: each control should produce auditable evidence.
- Operationally measurable: ownership, status, exceptions, test results, and improvement actions should be tracked.

## 6. AI Security Operating Model

The wiki supports the following end-to-end operating model:

<img class="figure" src="images/secure-ai-agent-operating-lifecycle.jpg" width="1024" height="724" alt="Secure AI agent operating lifecycle. Step 1, discover the AI use case or tool. Step 2, register intake and business owner. Step 3, classify data, users, integrations and criticality. Step 4, perform the AI risk assessment. Step 5, select the required security, privacy, sovereignty and compliance controls, informed by governance, regulations and frameworks through a policy decision point. Step 6, review architecture and vendor posture. Step 7, approve, reject or treat the risk. Step 8, implement secure design and controls, including a policy enforcement point and a tool and agent gateway. Step 9, validate through testing, proof of concept and red teaming. Step 10, deploy with monitoring, logging and incident response coverage. Step 11, collect evidence and perform periodic assurance. Telemetry, audit reports and incidents flow to the security operations centre, and the cycle returns to step 1.">

The cycle then repeats: each use case is reviewed, improved, renewed or retired, and the result feeds the next round of discovery.

## 7. AI Security Lifecycle Navigation

| Lifecycle Stage | Primary Activity | Required Wiki References | Typical Evidence |
|---|---|---|---|
| AI Discovery and Intake | Identify AI tools, use cases, data flows, business owner, and intended users. | [AI Risk Methodology](02_Risk_Management/02A_AI_Risk_Methodology.md), [AI Governance Operating Model](08_Governance/16_AI_Governance_Operating_Model.md) | Intake record, use-case description, business owner, data classification. |
| AI Risk Assessment | Assess business impact, data sensitivity, model exposure, access paths, and vendor dependencies. | [Enterprise AI Risk Register](02_Risk_Management/02B_Enterprise_AI_Risk_Register.md), [AI Security Control Objectives Library](03_Control_Library/03_AI_Security_Control_Objectives_Library.md) | Completed risk assessment, inherent/residual risk, treatment plan. |
| Architecture and Control Design | Define security architecture, data boundaries, identity model, logging, and control requirements. | [AI Security Control Objectives Library](03_Control_Library/03_AI_Security_Control_Objectives_Library.md), [Existing Security Control Baseline](03_Control_Library/04_Existing_Security_Control_Baseline.md), [Microsoft Security Overlap and AI Gaps](03_Control_Library/05_Microsoft_Security_Overlap_and_AI_Gaps.md) | Architecture review, control mapping, exception decisions. |
| AI User Adoption | Govern use of browser AI, enterprise copilots, external AI tools, and acceptable use. | Browser AI security standard, acceptable use standard, governance operating model | User guidance, approved tool list, access controls, awareness records. |
| AI-Assisted Development | Govern developers using AI coding assistants, coding agents, IDE plugins, and generated code. | [AI Coding Assistant and Coding Agent Security Standard](04_Domain_Standards/07_IDE_AI_Coding_Assistant_Security_Standard.md), [Developer Pipeline Checks](24_Builder_Track/04_Developer_Pipeline_Checks.md), [AI Product Developer Playbook](07_Role_Based_Playbooks/15A_AI_Product_Developer_Playbook.md) | Secure coding checklist, agent settings, hook and CI results, repository review, generated code validation. |
| Custom AI Application Build | Secure LLM apps, RAG pipelines, prompts, APIs, connectors, model gateways, and runtime controls. | [Custom AI Application Runtime Security Standard](04_Domain_Standards/08_Custom_AI_Application_Runtime_Security_Standard.md), [AI Red Team Playbook](06_Testing_and_Assurance/15C_AI_Red_Team_Playbook.md) | Threat model, secure design review, runtime control evidence. |
| Agentic AI Deployment | Govern agents that invoke tools, access systems, perform actions, or chain tasks. | [Agentic AI Security and Tool Governance](04_Domain_Standards/09_Agentic_AI_Security_and_Tool_Governance.md) | Tool permission matrix, approval rules, action logs, rollback controls. |
| Vendor Evaluation | Evaluate AI suppliers, cloud services, models, integrations, and data handling. | [AI Security Vendor Evaluation Master Framework](05_Vendor_Evaluation/11_AI_Security_Vendor_Evaluation_Master_Framework.md) | Vendor questionnaire, evidence pack, PoC results, risk decision. |
| Testing and Assurance | Validate controls through PoC tests, adversarial testing, red teaming, and evidence review. | [AI Security PoC Test Case Library](06_Testing_and_Assurance/13_AI_Security_PoC_Test_Case_Library.md), [AI Security Audit and Evidence Checklist](06_Testing_and_Assurance/14_AI_Security_Audit_and_Evidence_Checklist.md) | Test results, findings, remediation plan, audit checklist. |
| Monitoring and Operations | Monitor AI usage, suspicious prompts, data leakage, tool invocation, and incidents. | [Assurance: Testing, Monitoring and Response](00_Foundations/08-Assurance-Testing-Monitoring-and-Response.md), [Monitoring, Detection and Response test cases](10_Test_Case_Library/L17-monitoring-detection-and-response.md), runtime standard, governance operating model | Logs, alerts, incident records, response actions. |
| Audit and Continuous Improvement | Review governance effectiveness, control operation, exceptions, and maturity. | [AI Security Audit and Evidence Checklist](06_Testing_and_Assurance/14_AI_Security_Audit_and_Evidence_Checklist.md), [AI Governance Operating Model](08_Governance/16_AI_Governance_Operating_Model.md) | Audit evidence, management actions, maturity roadmap. |
| Regional Compliance (GCC) | Identify the UAE and other GCC instruments that apply, and record what has been verified against the primary text. | [GCC AI Regulatory Hub](11_GCC_AI_Compliance/01_GCC_AI_Regulatory_Hub.md), [Regulatory Crosswalk](11_GCC_AI_Compliance/07_Regulatory_Crosswalk.md), [templates T01 to T12](11_GCC_AI_Compliance/index.md) | Regulator register, impact assessments, residency attestation, bilingual notices. |
| Regional Compliance (EU) | Classify each system by AI Act role and risk tier, identify the EU instruments that apply, and record what has been verified against the primary text. | [EU AI Regulatory Hub](12_EU_AI_Compliance/01_EU_AI_Regulatory_Hub.md), [EU Regulatory Crosswalk](12_EU_AI_Compliance/07_Regulatory_Crosswalk.md), [templates T01 to T12](12_EU_AI_Compliance/index.md) | Classification records, impact assessments, transfer records, transparency notices, technical file index. |
| Regional Compliance (Other Jurisdictions) | Identify the national instruments that apply, and record what has been verified against the primary text. | [Australia](13_Australia_AI_Compliance/index.md), [Brazil](14_Brazil_AI_Compliance/index.md), [Canada](15_Canada_AI_Compliance/index.md), [China](16_China_AI_Compliance/index.md), [Hong Kong](26_Hong_Kong_AI_Compliance/index.md), [India](17_India_AI_Compliance/index.md), [Japan](18_Japan_AI_Compliance/index.md), [Singapore](19_Singapore_AI_Compliance/index.md), [South Korea](20_South_Korea_AI_Compliance/index.md), [UK](21_UK_AI_Compliance/index.md), [US](22_US_AI_Compliance/index.md) | Regulatory register, region-specific records and templates. |

## 8. Navigation by Role

| Role | Start Here | Secondary References | Expected Outcomes |
|---|---|---|---|
| Executive Management | [AI Governance Operating Model](08_Governance/16_AI_Governance_Operating_Model.md) | [Enterprise AI Risk Register](02_Risk_Management/02B_Enterprise_AI_Risk_Register.md), [AI Security Audit and Evidence Checklist](06_Testing_and_Assurance/14_AI_Security_Audit_and_Evidence_Checklist.md) | Clear AI risk posture, governance decisions, accountability, and audit readiness. |
| AI Product Owner | [AI Risk Methodology](02_Risk_Management/02A_AI_Risk_Methodology.md) | [Custom AI Application Runtime Security Standard](04_Domain_Standards/08_Custom_AI_Application_Runtime_Security_Standard.md), [AI Security PoC Test Case Library](06_Testing_and_Assurance/13_AI_Security_PoC_Test_Case_Library.md) | Approved risk treatment, implementation plan, release evidence. |
| AI Product Developer | [Secure Your First Agent: Ten Controls With Code](24_Builder_Track/01_Secure_Your_First_Agent.md) | [Custom AI Application Runtime Security Standard](04_Domain_Standards/08_Custom_AI_Application_Runtime_Security_Standard.md), [AI Product Developer Playbook](07_Role_Based_Playbooks/15A_AI_Product_Developer_Playbook.md), [AI Security PoC Test Case Library](06_Testing_and_Assurance/13_AI_Security_PoC_Test_Case_Library.md), [Guide for AI Practitioners in the GCC](11_GCC_AI_Compliance/02_Guide_AI_Practitioners.md), [Guide for AI Practitioners Working Under EU Rules](12_EU_AI_Compliance/02_Guide_AI_Practitioners.md) | Secure implementation aligned with required controls and test cases. |
| AI Security Researcher | [AI Security Market and Technology Landscape: Summary](01_Strategy_and_Market/01_AI_Security_Market_and_Technology_Landscape.md) | [AI Security Researcher Playbook](07_Role_Based_Playbooks/15B_AI_Security_Researcher_Playbook.md), [AI Security Glossary and Taxonomy](09_Reference/18_AI_Security_Glossary_and_Taxonomy.md) | Updated threat insights, control improvements, and emerging risk intelligence. |
| AI Red Teamer | [AI Red Team Playbook](06_Testing_and_Assurance/15C_AI_Red_Team_Playbook.md) | [Custom AI Application Runtime Security Standard](04_Domain_Standards/08_Custom_AI_Application_Runtime_Security_Standard.md), [Agentic AI Security and Tool Governance](04_Domain_Standards/09_Agentic_AI_Security_and_Tool_Governance.md) | Test plans, findings, exploit paths, recommended mitigations. |
| Security Engineering | [AI Security Control Objectives Library](03_Control_Library/03_AI_Security_Control_Objectives_Library.md) | [Existing Security Control Baseline](03_Control_Library/04_Existing_Security_Control_Baseline.md), [Microsoft Security Overlap and AI Gaps](03_Control_Library/05_Microsoft_Security_Overlap_and_AI_Gaps.md) | Implementable controls, baseline mapping, monitoring requirements. |
| Security Architecture | [AI Security Control Objectives Library](03_Control_Library/03_AI_Security_Control_Objectives_Library.md) | [Custom AI Application Runtime Security Standard](04_Domain_Standards/08_Custom_AI_Application_Runtime_Security_Standard.md), [Sovereign AI, UAE Compliance and Data Residency Requirements](04_Domain_Standards/10_Sovereign_AI_UAE_Compliance_and_Data_Residency.md) | Approved AI designs, control exceptions, reference architectures. |
| SOC and Incident Response | Runtime security standard | [Assurance: Testing, Monitoring and Response](00_Foundations/08-Assurance-Testing-Monitoring-and-Response.md), [AI for Security and AI-Enabled Threats](00_Foundations/10-AI-for-Security-and-AI-Enabled-Threats.md), [AI Incident Response and Forensics test cases](10_Test_Case_Library/D12-ai-incident-response-and-forensics.md), audit evidence checklist | Monitoring coverage, detection logic, investigation and response records. |
| Vendor Evaluation Team | [AI Security Vendor Evaluation Master Framework](05_Vendor_Evaluation/11_AI_Security_Vendor_Evaluation_Master_Framework.md) | [AI Security PoC Test Case Library](06_Testing_and_Assurance/13_AI_Security_PoC_Test_Case_Library.md), [T03 Vendor Due-Diligence GCC Addendum](11_GCC_AI_Compliance/T03_Vendor_Due_Diligence_GCC_Addendum.md), [T03 Supplier Due-Diligence EU Addendum](12_EU_AI_Compliance/T03_Supplier_Due_Diligence_EU_Addendum.md) | Consistent supplier scoring, risk decision, and evidence retained. |
| Governance and Compliance | [Enterprise AI Risk Register](02_Risk_Management/02B_Enterprise_AI_Risk_Register.md) | [Sovereign AI, UAE Compliance and Data Residency Requirements](04_Domain_Standards/10_Sovereign_AI_UAE_Compliance_and_Data_Residency.md), [AI Governance Operating Model](08_Governance/16_AI_Governance_Operating_Model.md), [GCC AI Regulatory Hub](11_GCC_AI_Compliance/01_GCC_AI_Regulatory_Hub.md), [Guide for Implementors](11_GCC_AI_Compliance/05_Guide_Implementors.md), [EU AI Regulatory Hub](12_EU_AI_Compliance/01_EU_AI_Regulatory_Hub.md) | Compliance mapping, risk treatment, approval records, and reporting. |
| Internal Audit | [AI Security Audit and Evidence Checklist](06_Testing_and_Assurance/14_AI_Security_Audit_and_Evidence_Checklist.md) | Control library, PoC evidence library, sovereignty requirements, [Guide for Auditors of AI Systems in the GCC](11_GCC_AI_Compliance/04_Guide_Auditors.md), [Guide for Auditors of AI Systems Under EU Rules](12_EU_AI_Compliance/04_Guide_Auditors.md) | Independent evidence validation and control effectiveness assessment. |

## 9. Core Repository Structure

```text
00_Foundations/
  Research paper "AI Security vs. Security of AI": terminology, two-axis model, threat taxonomy, reference architecture,
  assurance, standards, maturity roadmap, and references.

01_Strategy_and_Market/
  AI security market landscape, technology trends, threat intelligence, glossary, and taxonomy.

02_Risk_Management/
  Risk methodology, enterprise AI risk register, risk treatment, exception model, and risk mapping.

03_Control_Library/
  Control objectives, existing baseline, Microsoft overlap, control gaps, and implementation guidance.

04_Domain_Standards/
  Browser AI, AI coding assistants and coding agents (with pipeline gates), runtime AI applications, agentic AI,
  sovereignty, and data residency standards, sector overlays, and monitoring and adversarial ML for predictive models.

05_Vendor_Evaluation/
  Vendor master framework, supplier evidence model, and proof-of-concept scorecards.

06_Testing_and_Assurance/
  PoC tests, adversarial testing, red team methodology, audit checklist, and evidence library.

07_Role_Based_Playbooks/
  Persona-specific guidance for developers, researchers, red teamers, governance, audit, and operations.

08_Governance/
  Operating model, committee charters, decision rights, training plan, acceptable AI use, and illustrative
  operating defaults (exception limits, incident response times, monitoring thresholds, review calendar,
  release stages, log retention).

10_Test_Case_Library/
  {{n:tests}} detailed product evaluation test cases across {{n:layers}} AI lifecycle layers and 6 emerging domains, with reference index,
  lab prerequisites, and framework adoption guide.

11_GCC_AI_Compliance/
  Regulatory hub for the UAE, Saudi Arabia, Qatar, Bahrain and Oman, role guides, fill-in templates,
  fairness control drivers, regulatory crosswalk, and evidence register.

12_EU_AI_Compliance/
  Regulatory hub for the EU AI Act, GDPR and related EU instruments, role guides, fill-in templates,
  impact assessment and fairness control drivers, regulatory crosswalk, and evidence register.

13_Australia_AI_Compliance/
  Regulatory hub for Australia (Privacy Act automated-decision transparency, consumer law, APRA standards),
  role guide, two templates, and regulatory crosswalk.

14_Brazil_AI_Compliance/
  Regulatory hub for Brazil (LGPD, sector rules, pending AI bill PL 2338/2023), role guide, two templates,
  and regulatory crosswalk.

15_Canada_AI_Compliance/
  Regulatory hub for Canada (PIPEDA, Quebec Law 25, federal automated decision directive, OSFI E-23),\n  role guide, three templates, and regulatory crosswalk.

16_China_AI_Compliance/
  Regulatory hub for mainland China (generative AI, algorithm, deep synthesis, labelling and ethics review\n  measures, PIPL and data laws), role guide, three templates, and regulatory crosswalk.

17_India_AI_Compliance/
  Regulatory hub for India (DPDP Act and Rules, MeitY guidelines, RBI, SEBI, IRDAI, CERT-In), role guide,\n  three templates, and regulatory crosswalk.

18_Japan_AI_Compliance/
  Regulatory hub for Japan (AI Promotion Act, Guidelines for AI Business, APPI, copyright law), role guide,\n  two templates, and regulatory crosswalk.

19_Singapore_AI_Compliance/
  Regulatory hub for Singapore (IMDA frameworks including agentic AI, AI Verify, PDPA, MAS and CSA guidance),\n  role guide, three templates, and regulatory crosswalk.

20_South_Korea_AI_Compliance/
  Regulatory hub for South Korea (AI Basic Act, generative AI labelling, high-impact AI, domestic representative),\n  role guide, three templates, and regulatory crosswalk.

21_UK_AI_Compliance/
  Regulatory hub for the UK (UK GDPR, Data (Use and Access) Act 2025, ICO, FCA and PRA expectations),\n  role guide, three templates, and regulatory crosswalk.

22_US_AI_Compliance/
  Regulatory hub for the US (federal orders and enforcement, NIST AI RMF, state AI laws), role guide,\n  three templates, and regulatory crosswalk.

26_Hong_Kong_AI_Compliance/
  Regulatory hub for Hong Kong (HKMA guidance on responsible AI adoption, SFC generative AI circular, PCPD guidance, PDPO),
  role guide, one template, and regulatory crosswalk with a principle-by-principle HKMA crosswalk.

23_Framework_Crosswalks/
  Cross-references from this wiki to other frameworks: AI frameworks (FINOS AIGF, AI BCF, NIST AI RMF, NIST AI 600-1,
  ISO/IEC 42001, OWASP, MITRE ATLAS, OECD AI Principles), security frameworks (ISO/IEC 27001, NIST CSF, CIS Controls,
  SOC 2), secure development (NIST SSDF and SP 800-218A), payment card security (PCI DSS and the PCI SSC AI guidance),
  national audit frameworks (the CERT-In AI Security Auditing Guidelines) and a comparison of eight privacy laws.

24_Builder_Track/
  Start here if you are building with AI: ten controls for a first agent with reference code (guard, sandbox,
  egress proxy) and a runnable demo, privacy duties in code (DPDP consent, rights, retention, children's data),
  developer pipeline checks, and a vendor-neutral toolkit (AI code checker, MCP server, evidence export,
  instructions for every coding assistant), all with tests that run in CI.

25_Templates/
  Downloadable .xlsx and .docx templates built from the wiki: AI risk register, system inventory, use-case
  triage, vendor scorecard, audit checklist, control library and crosswalks, test case tracker, acceptable
  use policy, impact assessment, programme charter and incident report.

09_Reference/
  Glossary, taxonomy, update notes, incident casebook, and the regulatory verification status of each region.
```

## 10. Standards and Policy Hierarchy

```text
Enterprise AI Security Policy
│
├─ AI Governance Operating Model
├─ AI Risk Management Methodology
├─ AI Security Control Objectives Library
├─ AI User Adoption and Acceptable Use Standard
├─ AI-Assisted Development Security Standard
├─ Custom AI Application Runtime Security Standard
├─ Agentic AI Security and Tool Governance Standard
├─ Sovereign AI, UAE Compliance, and Data Residency Standard
├─ AI Vendor Evaluation Master Framework
├─ AI Testing, Red Teaming, and PoC Test Library
└─ AI Audit and Evidence Checklist
```

## 11. Governance and Accountability

| Function | Responsibility | Typical Evidence |
|---|---|---|
| AI Governance Committee | Provide strategic oversight, approve high-risk AI decisions, review exceptions, and monitor maturity. | Meeting minutes, approvals, risk acceptance records. |
| Business Owner | Own the AI use case, business justification, user population, operational impact, and benefits realization. | Business case, use-case record, user list, process ownership. |
| Data Owner | Confirm classification, permitted use, residency requirements, retention rules, and data-sharing limitations. | Data classification, data flow diagram, approval record. |
| Security Architecture | Approve target architecture, control design, exceptions, and reference patterns. | Architecture review, control mapping, exception register. |
| Security Engineering | Implement preventive and detective controls across identity, data, endpoint, network, cloud, application, and monitoring layers. | Configuration evidence, control test output, deployment records. |
| AI Engineering | Build and maintain AI workflows, prompts, model integrations, RAG pipelines, agents, and application controls. | Design documentation, repository controls, deployment logs. |
| SOC and Incident Response | Monitor AI activity, investigate events, respond to incidents, and recommend detection improvements. | SIEM alerts, incident tickets, investigation notes. |
| GRC and Compliance | Maintain framework mappings, compliance obligations, risk reporting, and audit coordination. | Control mapping, compliance assessment, evidence register. |
| Vendor Management | Coordinate AI supplier due diligence, contract requirements, evidence reviews, and renewal checkpoints. | Vendor assessment, contract clauses, SLA/security addenda. |
| Internal Audit | Independently validate governance, control design, operating effectiveness, and evidence quality. | Audit plan, findings, management action tracking. |

## 12. Control Framework Mapping

The wiki supports mapping AI security requirements to recognized control and governance frameworks. The detailed mapping should be maintained in the control library and audit checklist. How the instruments relate to each other is explained in [Governance, Standards and Regulation](00_Foundations/09-Governance-Standards-and-Regulation.md). UAE and other GCC instruments are listed one by one, with their verification status, in the [GCC AI Regulatory Hub](11_GCC_AI_Compliance/01_GCC_AI_Regulatory_Hub.md). The AI Act, GDPR and related EU instruments are listed the same way in the [EU AI Regulatory Hub](12_EU_AI_Compliance/01_EU_AI_Regulatory_Hub.md).

| Framework / Requirement Area | Wiki Mapping Purpose |
|---|---|
| ISO/IEC 27001 | Information security governance, risk management, access control, operations, supplier security, and audit evidence. See the [ISO/IEC 27001 Crosswalk](23_Framework_Crosswalks/08_ISO_IEC_27001_Crosswalk.md). |
| ISO/IEC 42001 | AI management system governance, accountability, lifecycle controls, risk treatment, and continuous improvement. |
| NIST AI RMF | AI risk identification, measurement, management, governance, and trustworthiness characteristics. |
| NIST AI 100-2 (Adversarial Machine Learning) | Shared vocabulary for attack classes and the scope of adversarial testing. See the [NIST AI 100-2 Crosswalk](23_Framework_Crosswalks/14_NIST_AI_100_2_Crosswalk.md). |
| ISO/IEC AI standards (38507, 42005, 42006, 23894, 5259 and others) | Board-level AI governance, impact assessment, certification audits, AI risk management and data quality. See the [ISO/IEC AI Standards Crosswalk](23_Framework_Crosswalks/15_ISO_IEC_AI_Standards_Crosswalk.md). |
| Trustworthy AI and ethics (EU HLEG, UNESCO, IEEE 7000 series) | Ethical requirements, well-being and bias considerations. See the [Trustworthy AI and Ethics Crosswalk](23_Framework_Crosswalks/16_Trustworthy_AI_Ethics_Crosswalk.md). The IEEE content is based on available public data. |
| International AI instruments (Council of Europe Framework Convention, G7 Hiroshima Process) | Treaty and international code of conduct commitments. See the [International AI Instruments Crosswalk](23_Framework_Crosswalks/17_International_AI_Instruments_Crosswalk.md). |
| AI Risk Map (RiskFramework.org) | Risk identification across twelve ownership domains, including strategy, finance, workforce and legal risks. See the [AI Risk Map Crosswalk](23_Framework_Crosswalks/18_AI_Risk_Map_Crosswalk.md). |
| OWASP Top 10 for LLM Applications (2026 edition) and for Agentic Applications | Application and agent risk categories for developer guidance, threat modeling, and test-case design. See the [OWASP Top 10 Crosswalk](23_Framework_Crosswalks/06_OWASP_Top_10_Crosswalk.md). |
| OWASP MCP Top 10 (beta) | Risks of agents that connect to tools and data through the Model Context Protocol. See the [OWASP MCP Top 10 Crosswalk](23_Framework_Crosswalks/19_OWASP_MCP_Top_10_Crosswalk.md). |
| OWASP Agent Control Standard (v0.1.0, pre-1.0) | A wire protocol that standardises where an agent's actions can be allowed, denied or sent for approval, and the audit record of each decision. See the [OWASP Agent Control Standard Crosswalk](23_Framework_Crosswalks/23_OWASP_Agent_Control_Standard_Crosswalk.md). |
| MITRE ATLAS | Adversary tactics and techniques against AI-enabled systems for threat-informed testing and incident description. |
| EU AI Act | Legal obligations for in-scope providers and deployers of AI systems. |
| NIST Cybersecurity Framework | Govern, Identify, Protect, Detect, Respond, and Recover coverage for AI-enabled systems. See the [NIST CSF Crosswalk](23_Framework_Crosswalks/09_NIST_CSF_Crosswalk.md). |
| CIS Controls | Practical safeguards for inventory, identity, access, endpoint, network, data protection, monitoring, and response. See the [CIS Controls Crosswalk](23_Framework_Crosswalks/10_CIS_Controls_Crosswalk.md). |
| SOC 2 | Trust Services Criteria for service organizations that put AI systems in the scope of an independent report. See the [SOC 2 Crosswalk](23_Framework_Crosswalks/11_SOC_2_Crosswalk.md). |
| OECD AI Principles | Values-based principles that many national AI policies borrow from. See the [OECD AI Principles Crosswalk](23_Framework_Crosswalks/12_OECD_AI_Principles_Crosswalk.md). |
| CERT-In AI Security Auditing Guidelines | Nine audit domains, four risk tiers and advanced AI requirements for AI systems audited in India. See the [CERT-In AI Security Auditing Guidelines Crosswalk](23_Framework_Crosswalks/22_CERT_In_AI_Security_Auditing_Guidelines_Crosswalk.md). |
| UAE Information Assurance and Cybersecurity Expectations | Alignment to local cybersecurity governance, data handling, hosting, resilience, and assurance obligations. |
| UAE Data Residency and Sovereignty Requirements | Jurisdictional control over regulated data, hosting location, cross-border processing, vendor access, and evidence. |
| Privacy and Data Protection Obligations | Data minimization, purpose limitation, consent/legal basis, retention, access, and breach response considerations. See the [Privacy Law Crosswalk](23_Framework_Crosswalks/13_Privacy_Law_Crosswalk.md). |

## 13. Key Control Domains

The control library should maintain detailed objectives, implementation guidance, evidence expectations, and test procedures for at least the following domains:

| Domain | Control Intent |
|---|---|
| AI Inventory and Intake | Maintain a complete register of AI tools, models, agents, data flows, owners, and approval status. |
| Data Protection | Prevent sensitive data disclosure through prompts, training, fine-tuning, logs, telemetry, plugins, or vendor access. |
| Identity and Access Management | Enforce least privilege, strong authentication, role-based access, service identity controls, and privileged action review. |
| Prompt and Input Security | Detect and reduce prompt injection, jailbreak attempts, malicious instructions, unsafe content, and data exfiltration prompts. |
| Output Validation | Manage hallucination, unsafe recommendations, policy violations, misinformation, and unsupported decisions. |
| RAG and Knowledge Security | Protect indexes, embeddings, retrieval permissions, source grounding, and document-level authorization. |
| Agent and Tool Governance | Control tool permissions, action approval, execution boundaries, rollback, and transaction logging. |
| Application and API Security | Secure AI application interfaces, model gateways, secrets, rate limits, session handling, and error handling. |
| Model and Vendor Risk | Evaluate model provenance, data usage, contractual protections, operational resilience, and third-party exposure. |
| Monitoring and Detection | Capture AI activity logs, anomalous prompts, tool calls, data movement, model misuse, and policy violations. |
| Incident Response | Define AI incident categories, escalation paths, investigation evidence, containment, and lessons learned. |
| Audit and Assurance | Maintain traceable evidence of control design, operation, testing, exceptions, and remediation. |

## 14. Vendor-Neutral Operating Rule

This wiki does not publish profiles of individual products or suppliers. Do not use vendor evaluation records as the primary source of truth for controls.

Controls and standards must remain vendor-neutral. Vendor documents should reference the relevant control objectives, evidence requirements, and PoC tests rather than replacing enterprise standards.

Your own vendor evaluation records should be used to record:

- Supplier capabilities and limitations.
- Contractual and compliance evidence.
- Data residency and processing details.
- Model and service security assurances.
- PoC test results.
- Known gaps, compensating controls, and residual risk decisions.

## 15. Wiki Maintenance and Publishing Rules

| Rule | Requirement |
|---|---|
| Ownership | Each wiki document must have a named owner and custodian. |
| Review Frequency | Controlled pages must be reviewed at least quarterly or after major AI, regulatory, or threat changes. |
| Change Control | Significant changes to standards, control objectives, or risk methodology require approval by the appropriate governance authority. |
| Evidence Linkage | Control pages should link to expected evidence, test cases, and audit checklist items. |
| Version History | Every controlled page must maintain a version history with date, author, approver, and summary of change. |
| Cross-Reference Consistency | Document names, control IDs, test IDs, and risk IDs must remain consistent across the wiki. |
| Vendor Neutrality | The wiki names no individual products or suppliers. Vendor evaluation records must map to standards and controls; they must not redefine them. |
| Exceptions | Exceptions must document business justification, compensating controls, expiry date, and approval authority. |

## 16. How to Use This Wiki

1. Start with the lifecycle stage that matches the AI initiative.
2. Use the role navigation table to identify the correct starting document.
3. Register the AI use case or tool before implementation or procurement.
4. Complete the AI risk assessment and apply required control objectives.
5. Use the domain standard that matches the AI implementation pattern.
6. Perform vendor assessment for third-party AI services, platforms, plugins, models, or integrations.
7. Run the required PoC and security tests before production use.
8. Collect evidence continuously for audit, compliance, and management reporting.
9. Update the risk register when controls, scope, vendors, models, or data flows change.
10. Review and improve controls based on incidents, findings, threat intelligence, and regulatory change.

## 17. Priority Implementation Roadmap

| Phase | Focus Area | Outcome |
|---|---|---|
| Phase 1 | Establish inventory, intake, risk methodology, and governance decision model. | AI initiatives become visible, owned, and risk-ranked. |
| Phase 2 | Publish control library, domain standards, and vendor evaluation framework. | Teams apply consistent controls and vendor due diligence. |
| Phase 3 | Implement testing, red teaming, monitoring, and evidence collection. | Security effectiveness becomes measurable and auditable. |
| Phase 4 | Mature reporting, metrics, automation, and continuous improvement. | AI security becomes operationalized and management-visible. |

A time-boxed version of this roadmap (30 days, 90 days, 6 months, 12 to 24 months) is in [Maturity Model and Roadmap](00_Foundations/11-Maturity-Model-and-Roadmap.md).

## 18. Success Metrics

| Metric | Why It Matters |
|---|---|
| Percentage of AI Tools Registered | Measures visibility and intake coverage. |
| Percentage of AI Use Cases Risk Assessed | Measures governance adoption. |
| High-Risk AI Initiatives with Approved Treatment Plans | Measures risk decision quality. |
| AI Vendors Assessed before Onboarding | Measures supplier governance coverage. |
| AI Applications with Completed Security Testing | Measures release readiness. |
| AI Systems with Monitoring and Logging Enabled | Measures operational visibility. |
| Open AI Control Exceptions past Expiry | Measures governance discipline. |
| Audit Evidence Completeness Score | Measures assurance readiness. |
| Number of AI Security Findings Remediated | Measures improvement execution. |

These metrics measure coverage. For control-effectiveness metrics such as injection test success rate, privileged-action gating, and time to disable, see [Assurance: Testing, Monitoring and Response](00_Foundations/08-Assurance-Testing-Monitoring-and-Response.md#85-metrics).

## 19. Document Governance

| Item | Value |
|---|---|
| Original Author | Nachiket Sathaye |
| Co-Author | Ankush Jain |
| Document Owner | AI Security Program |
| Custodian | Security Architecture Team |
| Status | Published |
| Review Cycle | Quarterly |
| Approval Authority | AI Governance Committee |
| Primary Users | AI, cybersecurity, GRC, compliance, vendor evaluation, operations, and audit teams |

## 20. Version History

The three latest versions, newest first. The full history since version 1.0 is in the [Update Notes](09_Reference/19_Update_Notes.md#full-version-history).

| Version | Date | Author | Summary of Change |
|---|---|---|---|
| 2.72 | 2026-12-25 | Nachiket Sathaye | Weekly crosswalk verification, week ending 26 December 2026 (the EU night of 20 December, the GCC night of 21 December, the India and UK night of 22 December, the Singapore, US and South Korea night of 23 December, the Australia, Brazil, Canada, China and Japan night of 24 December and the framework crosswalks night of 25 December so far). EU row E17 is split: E17 is now EN 18286:2026, whose reference was published in the Official Journal by Implementing Decision (EU) 2026/2274 of 12 October 2026 with no restriction in its Annex (read in the Slovenian OJ text on EUR-Lex), and new row E17a keeps the CEN-CENELEC JTC 21 drafts. E18 now says ISO/IEC 42001 is not harmonised. E12 records the Commission's draft addendum on the new Article 5 prohibitions, out for consultation until 8 January 2027. GCC row S9 now cites the Saudi Copyright Law in the official gazette (Royal Decree M/169, published 13 February 2026, Article 26(4) on copying works to develop AI), and U5's retrieval date was refreshed (pull request #72). For the UK, UK5 now quotes the FCA's speech of 19 October 2026 on embedding 6 of the 7 Mills Review recommendations, UK7 cites Ofcom's page on AI chatbots under the Online Safety Act, and UK9's retrieval date was refreshed (pull request #73). For India, IN3 records that no Data Protection Board appointment was reported by 5 December 2026, and IN8 records IRDAI's AI working group from a press report. For the US, US5 records, from secondary sources, that Colorado's final rules on automated decision-making are reported to take effect on 14 January 2027 and that the Attorney General has said ADMT Act enforcement will wait three months after the effective date. For Australia, AU6b records that the Online Safety Amendment (Digital Duty of Care) Act 2026 (No. 117, 2026) was assented to on 2 December 2026, with eSafety powers over fake nude apps from 3 December 2026 and the duty of care from 2 December 2027 (read on the Federal Register of Legislation). For Brazil, BR1 records the rapporteur's preliminary plenary opinions of 16 December 2026 and the reported postponement of the vote to February 2027. For Japan, JP4 records PPC guideline amendments taking effect on 17 January 2027. The MITRE ATLAS, Trustworthy AI and Ethics Standards and International AI Instruments crosswalks were due on 25 December; their primary pages could not be read and nothing changed. Numbered 2.72 because 2.71 (week ending 19 December 2026) is already live. See the [Update Notes](09_Reference/19_Update_Notes.md#week-ending-26-december-2026-crosswalk-verification). |
| 2.71 | 2026-12-19 | Nachiket Sathaye | Weekly crosswalk verification, week ending 19 December 2026 (the nights of 18 and 19 December, after version 2.70): the MITRE ATLAS, NIST AI 100-2 and ISO/IEC AI Standards crosswalks checked for changes, and the weekly roll-up of pending items across all regions. MITRE published ATLAS release 2026.11 on 27 November 2026; the control library now names that release and uses its new names for AML.T0018 (Manipulate AI Model Artifact) and AML.T0067 (LLM Response Components Manipulation). The NIST AI 100-2 table matches the index of the 2025 report; the page now notes NIST's draft of the next edition (SP 2400-102 E2026, 9 November 2026) and a known error in the 2025 index. All editions on the ISO/IEC AI Standards page are current; amendments and a new edition under development are now listed. Brazil's AI bill (BR1): the Chamber confirms urgency was approved on 16 December 2026, and its vote on the merits was put back to 21 December. No mapping changed. See the [Update Notes](09_Reference/19_Update_Notes.md#week-ending-19-december-2026-crosswalk-verification). |
| 2.70 | 2026-12-17 | Nachiket Sathaye | Weekly crosswalk verification, week ending 19 December 2026 (the nights of 14 to 17 December so far): the GCC, India, UK, Singapore, US, South Korea, Australia, Brazil, Canada, China and Japan crosswalks checked for changes. New row GCC U13, tagged [Reported], for the UAE Federal Decree-Law on the use of AI systems by federal entities, issued 8 December 2026 according to press reports; its number, Gazette text and in-force date are still to be checked. UK4 records the ICO's final guidance on automated decision-making, including profiling, published 9 December 2026 (read on the ICO's page). India IN7 adds SEBI's page for the 2025 Intermediaries amendment as a source; still [Reported]. Singapore SG8 records that the provisions on entities of special cybersecurity interest are in force since 30 October 2026. For South Korea, two amending acts are recorded from law.go.kr: AI training data (KR1, in force 21 April 2027) and personal information for AI development (KR7, in force 9 March 2027). For the US, Colorado's final rules on automated decision-making (US5), California SB 1000 (US7), the New York RAISE Act text effective 1 January 2027 (US11) and the HIPAA Privacy Rule final rule (US17) are recorded, with notes and sources for US4, US12, US14 and US16. For Australia, AU6a now says the NSW Digital Work Systems Act is only partly in force, AU2 is in force since 10 December 2026, and new row AU6b, tagged [Reported], covers the Digital Duty of Care law passed by Parliament. Brazil BR1 records the reported urgency vote of 16 December 2026 on the AI bill, and BR4 adds the medical council's AI resolution. Canada CA4 (Directive on Automated Decision-Making) is proposed for [Verified] against the Treasury Board's text. China has a new row CN10 for the revised draft Internet Information Services Measures, and notes are added for AU6, AU8, CA1, CA7, CN7, CN8, JP4 and JP6. Apart from CA4 and the new rows, no tag changed. Numbered 2.70 because the week 50 roll-up went live as 2.69 the same day. See the [Update Notes](09_Reference/19_Update_Notes.md#week-ending-19-december-2026-crosswalk-verification). |

## 21. Quick Links

- [Builder Track](24_Builder_Track/index.md): [Secure Your First Agent: Ten Controls With Code](24_Builder_Track/01_Secure_Your_First_Agent.md) and the [Builder Toolkit](24_Builder_Track/05_Builder_Toolkit.md)
- [Foundations: AI Security vs. Security of AI](00_Foundations/index.md)
- [AI Security Market and Technology Landscape: Summary](01_Strategy_and_Market/01_AI_Security_Market_and_Technology_Landscape.md)
- [AI Risk Methodology](02_Risk_Management/02A_AI_Risk_Methodology.md)
- [Enterprise AI Risk Register](02_Risk_Management/02B_Enterprise_AI_Risk_Register.md)
- [AI Security Control Objectives Library](03_Control_Library/03_AI_Security_Control_Objectives_Library.md)
- [Existing Security Control Baseline](03_Control_Library/04_Existing_Security_Control_Baseline.md)
- [Microsoft Security Overlap and AI Gaps](03_Control_Library/05_Microsoft_Security_Overlap_and_AI_Gaps.md)
- [Custom AI Application Runtime Security Standard](04_Domain_Standards/08_Custom_AI_Application_Runtime_Security_Standard.md)
- [Agentic AI Security and Tool Governance](04_Domain_Standards/09_Agentic_AI_Security_and_Tool_Governance.md)
- [Sovereign AI, UAE Compliance and Data Residency Requirements](04_Domain_Standards/10_Sovereign_AI_UAE_Compliance_and_Data_Residency.md)
- [AI Security Vendor Evaluation Master Framework](05_Vendor_Evaluation/11_AI_Security_Vendor_Evaluation_Master_Framework.md)
- [AI Security PoC Test Case Library](06_Testing_and_Assurance/13_AI_Security_PoC_Test_Case_Library.md)
- [Test Case Library ({{n:tests}} cases, {{n:layers}} layers and 6 emerging domains)](10_Test_Case_Library/index.md)
- [GCC AI Compliance (regulatory hub, role guides and templates)](11_GCC_AI_Compliance/index.md)
- [EU AI Compliance (AI Act hub, role guides and templates)](12_EU_AI_Compliance/index.md)
- [Australia AI Compliance (regulatory hub, role guide and templates)](13_Australia_AI_Compliance/index.md)
- [Brazil AI Compliance (regulatory hub, role guide and templates)](14_Brazil_AI_Compliance/index.md)
- [Canada AI Compliance (regulatory hub, role guide and templates)](15_Canada_AI_Compliance/index.md)
- [China AI Compliance (regulatory hub, role guide and templates)](16_China_AI_Compliance/index.md)
- [India AI Compliance (regulatory hub, role guide and templates)](17_India_AI_Compliance/index.md)
- [Japan AI Compliance (regulatory hub, role guide and templates)](18_Japan_AI_Compliance/index.md)
- [Singapore AI Compliance (regulatory hub, role guide and templates)](19_Singapore_AI_Compliance/index.md)
- [South Korea AI Compliance (regulatory hub, role guide and templates)](20_South_Korea_AI_Compliance/index.md)
- [UK AI Compliance (regulatory hub, role guide and templates)](21_UK_AI_Compliance/index.md)
- [US AI Compliance (regulatory hub, role guide and templates)](22_US_AI_Compliance/index.md)
- [Hong Kong AI Compliance (regulatory hub, role guide and template)](26_Hong_Kong_AI_Compliance/index.md)
- [Framework Crosswalks (AI frameworks, NIST AI 100-2, ISO/IEC AI standards, trustworthy AI and ethics, international instruments, ISO/IEC 27001, NIST CSF, CIS Controls, SOC 2, OECD AI Principles, the CERT-In audit guidelines and privacy laws)](23_Framework_Crosswalks/index.md)
- [Templates (AI risk register, inventory, triage, vendor scorecard, audit checklist, control library, test tracker, acceptable use policy and impact assessment)](25_Templates/index.md)
- [Community Rules](community-rules.md)
- [AI Security Audit and Evidence Checklist](06_Testing_and_Assurance/14_AI_Security_Audit_and_Evidence_Checklist.md)
- [AI Product Developer Playbook](07_Role_Based_Playbooks/15A_AI_Product_Developer_Playbook.md)
- [AI Security Researcher Playbook](07_Role_Based_Playbooks/15B_AI_Security_Researcher_Playbook.md)
- [AI Red Team Playbook](06_Testing_and_Assurance/15C_AI_Red_Team_Playbook.md)
- [AI Governance Operating Model](08_Governance/16_AI_Governance_Operating_Model.md)
- [AI Security Glossary and Taxonomy](09_Reference/18_AI_Security_Glossary_and_Taxonomy.md)
- [Update Notes (latest changes by date)](09_Reference/19_Update_Notes.md)

## 22. About the Author

<div class="profile-head"><img class="profile-photo" src="assets/nachiket-sathaye.jpg" alt="Nachiket Sathaye" width="88" height="88"><p><strong>Nachiket Sathaye</strong><br><strong>Cybersecurity Leader, AI Security and Governance</strong></p></div>

Cybersecurity professional with 20+ years of experience across Critical Infrastructure, BFSI and Manufacturing. I work at both the technical and the executive level, aligning GRC, Zero Trust, security architecture and AI governance with business outcomes.

My current focus is helping organisations adopt GenAI, RAG and agentic systems securely across the full AI lifecycle, and building NIST AI RMF, ISO/IEC 42001, EU AI Act and Responsible AI principles into enterprise programmes.

LinkedIn: [linkedin.com/in/nachiket-sathaye](https://www.linkedin.com/in/nachiket-sathaye/)

## 23. About the Co-Author

<div class="profile-head"><img class="profile-photo" src="assets/ankush-jain.jpg" alt="Ankush Jain" width="88" height="88"><p><strong>Ankush Jain</strong><br><strong>Cybersecurity Governance &amp; Risk Leader | AI Security &amp; Digital Trust Strategist | CISSP, CCSP</strong></p></div>

Governance-focused cybersecurity leader with 19+ years of experience protecting critical infrastructure and global enterprises across MENA and APAC. I specialize in cybersecurity governance, enterprise risk management, AI risk reviews, and digital trust frameworks that enable organizations to embrace transformation securely.

LinkedIn: [linkedin.com/in/ankushjai](https://www.linkedin.com/in/ankushjai/)
