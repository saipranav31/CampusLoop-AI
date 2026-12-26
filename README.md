<div align="center">

# CampusLoop

### Intelligent Campus Services. Connected Experiences.

An AI-powered enterprise application that transforms campus operations through intelligent automation, smart matching and secure digital service delivery.

![ServiceNow](https://img.shields.io/badge/ServiceNow-62D84E?style=for-the-badge)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-7C3AED?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Automation](https://img.shields.io/badge/Automation-2563EB?style=for-the-badge)

**Team HackHive | BVC College of Engineering**

**HackNow — In Collaboration with TCS**

</div>

---

## Overview

**CampusLoop** is a unified campus management application built on ServiceNow, integrating campus service requests and intelligent Lost & Found operations.

The platform brings together AI agents, automated workflows, QR-based accessibility and secure ownership verification to connect students, campus staff and administrators within a single digital ecosystem.

<div align="center">

| Campus Services | Custom Tables | AI Agents | Configured Workflows |
|:---:|:---:|:---:|:---:|
| **6** | **8** | **3** | **5** |

</div>

---

## The Challenge & Our Solution

| Challenge | CampusLoop Solution |
|---|---|
| Fragmented campus services and paperwork | Unified digital service gateway |
| Difficulty recovering lost belongings | Intelligent weighted matching engine |
| Manual categorization and claim review | Specialized AI agents |
| Unauthorized item collection | Secure six-digit handover verification |
| Delayed approvals and departmental coordination | Configurable workflow automation |
| Limited accessibility and operational visibility | QR gateway and role-based dashboards |

---

## Application Showcase

### End-to-End Working Demonstration

Experience the complete CampusLoop lifecycle, from service request submission and intelligent item matching to AI-assisted claim processing, automated approvals and secure handover.


https://github.com/user-attachments/assets/ded38e80-54c6-4ccb-84ea-3e3b90a686fc


### Frontend & User Experience

Explore our Student Portal, Staff Workspace and Admin Command Center, showcasing role-based navigation, interactive dashboards and unified campus accessibility.


https://github.com/user-attachments/assets/d1e6d0a9-0902-4f6e-a8ac-d6c002998d1a

---

## Application Workflow

```mermaid
flowchart TD

    A["CampusLoop<br/>Student Portal · QR Gateway"]
    A --> B["Campus Services"]
    A --> C["Intelligent Lost & Found"]

    B --> D["Request Submission<br/>Dynamic Service Forms"]
    D --> E["Request Matrix<br/>Routing & Approvals"]
    E --> F["Department Fulfillment<br/>Request Completion"]

    C --> G["Lost / Found Reporting<br/>AI Auto Tagging"]
    G --> H["Weighted Smart Matching<br/>AI Match Explanation"]
    H --> I["Ownership Claim<br/>AI Claim Summarization"]
    I --> J["Staff Verification<br/>Approval & Reservation"]
    J --> K["Six-Digit Code<br/>Secure Handover"]

    F --> L["Centralized Monitoring<br/>Notifications · Status · Dashboards"]
    K --> L

    classDef access fill:#172554,stroke:#3B82F6,color:#FFFFFF,stroke-width:2px;
    classDef service fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:1.5px;
    classDef ai fill:#EDE9FE,stroke:#8B5CF6,color:#4C1D95,stroke-width:1.5px;
    classDef security fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px;
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px;

    class A access;
    class B,D,E,F service;
    class C,G,H,I ai;
    class J,K security;
    class L success;
```

---

## Engineering & Innovation

### Agentic AI

Three specialized AI agents assist the Lost & Found lifecycle, transforming unstructured information into actionable insights.

| AI Agent | Implemented Capability |
|---|---|
| **CL Auto Tag** | Intelligent item categorization |
| **CL Match Explainer** | Human-readable explanations for potential matches |
| **CL Claim Summarizer** | AI-assisted claim review and decision support |

AI assists the verification process while ownership approval remains under authorized human control.

### Intelligent Matching Engine

A weighted matching algorithm evaluates lost and found records using three parameters.

| Matching Parameter | Contribution |
|---|---:|
| Item Category | 40% |
| Campus Location | 35% |
| Date Compatibility | 25% |

**Strong Match Threshold — 75/100**

The engine combines deterministic scoring with AI-generated explanations to support transparent and privacy-controlled matching.

### Secure Digital Handover

An ownership verification mechanism combining claim approval, item reservation, six-digit code generation, server-side validation and controlled state transitions.

### QR-Based Accessibility

A single QR code connects users to the CampusLoop Services Gateway, providing convenient access to campus services, item reporting and claim submission.

### Configurable Service Automation

A centralized Request Matrix manages service-specific approval requirements, departmental routing and fulfillment without requiring separate workflows for every campus service.

---

## Technical Architecture

```mermaid
flowchart TD

    A["Experience Layer<br/>Student Portal · Staff Workspace · Admin"]
    B["UI Builder<br/>Record Producers · QR Gateway"]

    A --> B

    B --> C["Application Logic<br/>JavaScript · Business Rules · Script Includes"]

    C --> D["Intelligence Layer<br/>3 AI Agents · Smart Matching"]
    C --> E["Automation Layer<br/>Flows · Approvals · Notifications"]

    D <--> E

    D --> F["ServiceNow Data Layer<br/>8 Custom Tables · Task Extensions"]
    E --> F

    G["Security & Governance<br/>ACLs · Roles · State Validation"]

    G -.-> B
    G -.-> C
    G -.-> F

    classDef experience fill:#172554,stroke:#3B82F6,color:#FFFFFF,stroke-width:2px;
    classDef frontend fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:1.5px;
    classDef logic fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px;
    classDef intelligence fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:1.5px;
    classDef automation fill:#FFEDD5,stroke:#EA580C,color:#7C2D12,stroke-width:1.5px;
    classDef database fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px;
    classDef security fill:#FCE7F3,stroke:#DB2777,color:#831843,stroke-width:1.5px;

    class A experience;
    class B frontend;
    class C logic;
    class D intelligence;
    class E automation;
    class F database;
    class G security;
```

---

## What We Built

| Application Layer | Technical Implementation |
|---|---|
| **Data Architecture** | 8 custom tables, Task extensions, reference relationships, database indexes and CSV transform maps |
| **Backend Engineering** | Business Rules, Script Includes, Glide API, claim validation and weighted matching |
| **Artificial Intelligence** | 3 specialized AI agents integrated with application workflows |
| **Workflow Automation** | Configurable service routing, approvals, claim enrichment and scheduled automation |
| **Frontend Engineering** | UI Builder dashboards, record producers, dynamic forms and role-based navigation |
| **Security** | Record-level and field-level ACLs, duplicate claim prevention and secure handover validation |
| **Application Integration** | QR gateway, email notifications and automated record updates |
| **Quality Assurance** | Role impersonation, functional testing and access validation |

### Data Model

`Campus Location` · `Request Matrix` · `Lost Item` · `Found Item` · `Claim` · `Service Request Task` · `Match` · `Activity Log`

### Workflow Automation

| Automation | Purpose |
|---|---|
| Universal Service Flow | Centralized request routing and fulfillment |
| Claim & Match AI Enrichment | Intelligent matching and AI-assisted claim processing |
| 30-Day Unclaimed Escalation | Automated escalation of unclaimed items |
| Weekly Loss Hotspot Digest | Periodic insights into item-loss patterns |
| Nightly Re-Match | Scheduled matching re-evaluation — configured, currently inactive in the last recorded setup |

---

## Role-Based Application Experience

| Student Portal | Staff Workspace | Admin Command Center |
|---|---|---|
| Campus service requests | Claim verification | Operational monitoring |
| Lost & Found reporting | Custody management | Centralized visibility |
| Ownership claims | Request fulfillment | Administrative oversight |
| Request and claim tracking | Approval records | Application management |

---

## Technology Stack

![ServiceNow](https://img.shields.io/badge/ServiceNow-Studio-62D84E?style=flat-square)
![AI Agent Studio](https://img.shields.io/badge/AI_Agent-Studio-7C3AED?style=flat-square)
![Now Assist](https://img.shields.io/badge/Now-Assist-9333EA?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Glide API](https://img.shields.io/badge/Glide-API-0891B2?style=flat-square)
![UI Builder](https://img.shields.io/badge/UI-Builder-2563EB?style=flat-square)
![Flow Designer](https://img.shields.io/badge/Flow-Designer-EA580C?style=flat-square)
![Business Rules](https://img.shields.io/badge/Business-Rules-475569?style=flat-square)
![Script Includes](https://img.shields.io/badge/Script-Includes-475569?style=flat-square)
![ACLs](https://img.shields.io/badge/Access-Control-DC2626?style=flat-square)
![QR Code](https://img.shields.io/badge/QR-Integration-0D9488?style=flat-square)

---

## Operational Value

- Unified access to essential campus services.
- Reduced manual coordination through automated routing.
- Intelligent and explainable Lost & Found matching.
- Secure, controlled and traceable item recovery.
- AI-assisted decision-making with human oversight.
- Centralized operational visibility across campus departments.

---

## Meet Team HackHive

| Team Member | Role & Contribution |
|---|---|
| **Pedaprolu Sai Pranav** | Team Lead — Solution Architecture, AI Agent Development, Application Integration & Project Coordination |
| **Kesanakurthi Mani Deepika** | Backend Developer — Database Architecture, Business Logic, Smart Matching & Platform Security |
| **Akula Bala Ayyappa Swami Naidu** | Frontend Developer — UI/UX, UI Builder, Role-Based Dashboards & QR Integration |
| **Konapakula Bhavani Vignesh** | Workflow Developer — Workflow Automation, Approvals, Task Routing & Scheduled Automations |

**BVC College of Engineering, Rajahmundry**

---

<div align="center">

## CampusLoop

**Built with Intelligence. Designed for People.**

Developed by Team HackHive

</div>
