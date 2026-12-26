# CampusLoop — AI-Powered Campus Service Management

> One Campus. One Platform. Intelligent Services.

![ServiceNow](https://img.shields.io/badge/ServiceNow-Platform-62D84E?style=for-the-badge)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-Enabled-8A2BE2?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Development-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Automation](https://img.shields.io/badge/Workflow-Automation-0078D4?style=for-the-badge)
![Security](https://img.shields.io/badge/Role_Based-Security-DC3545?style=for-the-badge)

**Developed by Team HackHive | BVC College of Engineering, Rajahmundry**

**HackNow — ServiceNow Hackathon in collaboration with TCS**

---

## Project Overview

CampusLoop is an AI-powered enterprise application developed on the ServiceNow platform to digitalize campus operations through centralized service management and an intelligent Lost & Found system.

The application combines agentic AI, weighted smart matching, automated approvals, QR-based accessibility, secure item handover and role-based dashboards within a unified digital ecosystem.

| 6 Campus Services | 8 Custom Tables | 3 AI Agents |
| :---: | :---: | :---: |
| Intelligent Lost & Found | QR-Based Access | Secure Handover |

---

## Problem Statement & Our Solution

| Existing Challenges | CampusLoop Solution |
|---|---|
| Manual paperwork and long queues | Centralized digital service requests |
| Fragmented campus departments | Unified service management platform |
| Difficulty recovering lost belongings | Intelligent Lost & Found matching |
| Manual item categorization | AI-powered automatic tagging |
| Unclear matching results | AI-generated match explanations |
| Unauthorized ownership claims | Staff verification and secure handover codes |
| Manual approvals and task assignments | Automated workflows and approval routing |
| Limited operational visibility | Role-based dashboards and tracking |
| Difficulty accessing campus services | Single QR-based service gateway |

---

## Application Showcase

### 1. End-to-End Working Demonstration

Explore the complete application lifecycle, including campus service requests, intelligent Lost & Found, AI agents, smart matching, automated approvals, claim verification and secure item handover.

FIRST_VIDEO_URL

### 2. Frontend & User Experience

Explore the application interfaces, Student Portal, Staff Workspace, Admin Command Center, interactive dashboards and role-based navigation developed using ServiceNow UI Builder.

SECOND_VIDEO_URL

---

## Core Application Modules

### Campus Service Request Management

A centralized request management system supporting six configurable campus services.

| Service | Functionality |
|---|---|
| Bonafide Certificate | Academic certificate requests |
| ID Card Replacement | Replacement of lost or damaged ID cards |
| Hostel Issue | Hostel-related service requests |
| Transport Pass | Campus transport pass requests |
| Library Clearance | Library clearance processing |
| Course Registration | Academic course registration requests |

All services are managed through a centralized Request Matrix, enabling configurable approvals, departmental routing, task assignments and request tracking.

### Intelligent Lost & Found

- Lost and found item reporting
- AI-powered item categorization
- Weighted matching engine
- Privacy-controlled matching results
- Ownership claim submission
- AI-assisted claim review
- Secure item reservation and handover
- Automated notifications and custody tracking

---

## Key Innovations

### 1. Agentic AI Integration

Three specialized AI agents enrich application records and assist students and staff throughout the Lost & Found lifecycle.

| AI Agent | Responsibility |
|---|---|
| CL Auto Tag | Automatically categorizes reported items |
| CL Match Explainer | Generates understandable explanations for potential matches |
| CL Claim Summarizer | Summarizes claim information to assist authorized staff during ownership verification |

```mermaid
flowchart LR
    A["Item Report"] --> B["CL Auto Tag"]
    B --> C["Smart Matching Engine"]
    C --> D["CL Match Explainer"]
    D --> E["Claim Submission"]
    E --> F["CL Claim Summarizer"]
    F --> G["Staff Verification"]
    G --> H["Secure Handover"]
```

AI agents assist categorization, explanation and decision support, while final ownership approval remains under authorized human control.

### 2. Intelligent Matching Engine

CampusLoop uses a weighted scoring mechanism to identify potential matches between lost and found items.

| Matching Parameter | Weight |
|---|---:|
| Item Category | 40% |
| Campus Location / Zone | 35% |
| Date Compatibility | 25% |
| **Total** | **100%** |

**Strong Match Threshold: 75/100**

```mermaid
flowchart TD
    A["Lost Item Record"] --> C["Weighted Matching Engine"]
    B["Found Item Record"] --> C

    C --> D["Category - 40%"]
    C --> E["Location - 35%"]
    C --> F["Date - 25%"]

    D --> G["Calculate Match Score"]
    E --> G
    F --> G

    G --> H{"Score >= 75?"}
    H -->|Yes| I["Strong Match"]
    H -->|No| J["Below Strong Match Threshold"]

    I --> K["AI Match Explanation"]
    K --> L["Privacy-Controlled Match Result"]
```

The matching score identifies potential matches without automatically establishing item ownership.

### 3. QR-Based Campus Accessibility

A single QR gateway provides convenient access to CampusLoop services without requiring users to manually navigate multiple application modules.

```mermaid
flowchart LR
    A["Scan CampusLoop QR"] --> B["Campus Services Gateway"]
    B --> C["Report Lost Item"]
    B --> D["Report Found Item"]
    B --> E["Submit Claim"]
    B --> F["Campus Service Requests"]
```

**Implementation:** QR generation using JavaScript and jQuery QR Code integration, connected to the CampusLoop service gateway.

### 4. Secure Six-Digit Handover

CampusLoop implements a controlled item recovery process to prevent unauthorized collection of recovered belongings.

```mermaid
flowchart LR
    A["Claim Approved"] --> B["Reserve Item"]
    B --> C["Generate Six-Digit Code"]
    C --> D["Notify Claimant"]
    D --> E["Staff Code Verification"]
    E --> F{"Valid Code?"}
    F -->|Yes| G["Complete Handover"]
    F -->|No| H["Reject Attempt"]
```

The handover mechanism uses server-side validation, claim state controls, duplicate claim prevention and automated record updates.

---

## End-to-End Application Workflow

```mermaid
flowchart TD
    A["Student Accesses CampusLoop"] --> B["Student Portal / QR Gateway"]

    B --> C{"Select Application Module"}

    C -->|Campus Services| D["Select Service"]
    D --> E["Submit Service Request"]
    E --> F["Request Matrix Lookup"]
    F --> G{"Approval Required?"}

    G -->|Yes| H["Department Approval"]
    H --> I{"Approved?"}
    I -->|No| J["Reject and Update Request"]
    I -->|Yes| K["Assign Fulfillment Task"]

    G -->|No| K
    K --> L["Department Processes Request"]
    L --> M["Complete Service Request"]
    M --> N["Update Status and Notify Student"]

    C -->|Lost and Found| O["Report Lost or Found Item"]
    O --> P["AI-Assisted Item Tagging"]
    P --> Q["Weighted Smart Matching"]
    Q --> R{"Strong Match Found?"}

    R -->|No| S["Maintain Item Record"]
    R -->|Yes| T["AI Match Explanation"]

    T --> U["Student Submits Claim"]
    U --> V["AI Claim Summarization"]
    V --> W["Authorized Staff Review"]

    W --> X{"Ownership Verified?"}
    X -->|No| Y["Reject Claim"]
    X -->|Yes| Z["Approve and Reserve Item"]

    Z --> AA["Generate Secure Handover Code"]
    AA --> AB["Notify Claimant"]
    AB --> AC["Desk Staff Verify Code"]

    AC --> AD{"Code Valid?"}
    AD -->|No| AE["Reject Verification Attempt"]
    AE --> AC

    AD -->|Yes| AF["Complete Item Handover"]
    AF --> AG["Update Claim and Item Status"]

    N --> AH["Administrative Monitoring"]
    AG --> AH
    S --> AH
    J --> AH
    Y --> AH
```

---

## Technical Architecture

```mermaid
flowchart TD

    subgraph ACCESS["User Access Layer"]
        A["Students"]
        B["Campus Staff"]
        C["Administrators"]
        D["QR Gateway"]
    end

    subgraph FRONTEND["Presentation Layer"]
        E["Student Portal"]
        F["Staff Workspace"]
        G["Admin Command Center"]
        H["UI Builder / Record Producers"]
    end

    subgraph BACKEND["Application Logic Layer"]
        I["Business Rules"]
        J["Script Includes"]
        K["Client Scripts and UI Policies"]
        L["Smart Matching Engine"]
    end

    subgraph AUTOMATION["Workflow Automation Layer"]
        M["Universal Service Flow"]
        N["Claim and Match Enrichment"]
        O["Scheduled Automations"]
        P["Approvals and Notifications"]
    end

    subgraph AI["Agentic AI Layer"]
        Q["CL Auto Tag"]
        R["CL Match Explainer"]
        S["CL Claim Summarizer"]
    end

    subgraph DATABASE["ServiceNow Data Layer"]
        T["8 Custom Tables"]
        U["Native Task and User Tables"]
        V["Table Relationships and Indexes"]
    end

    subgraph SECURITY["Security Layer"]
        W["Role-Based Access"]
        X["Record and Field ACLs"]
        Y["Claim and Handover Validation"]
    end

    A --> E
    D --> E
    B --> F
    C --> G

    E --> H
    F --> H
    G --> H

    H --> BACKEND
    BACKEND --> AUTOMATION
    AUTOMATION <--> AI

    BACKEND --> DATABASE
    AUTOMATION --> DATABASE

    SECURITY -.-> FRONTEND
    SECURITY -.-> BACKEND
    SECURITY -.-> DATABASE
```

---

## Application Development & Implementation

| Application Layer | What We Developed |
|---|---|
| Database Architecture | Eight custom tables, reference relationships, Task extensions and database indexes |
| Backend Development | Business Rules, Script Includes, Glide API and server-side validations |
| Client-Side Logic | Client Scripts, UI Policies and dynamic form behavior |
| Artificial Intelligence | Three specialized AI agents for tagging, explanations and summarization |
| Matching Engine | Weighted scoring and strong-match identification |
| Workflow Automation | Service routing, approvals, claim enrichment and scheduled workflows |
| Security | Role-based permissions, record-level ACLs and field-level privacy |
| Frontend Development | UI Builder pages, dashboards, record producers and navigation |
| QR Integration | Centralized QR generation and campus service accessibility |
| Notifications | Automated approval and claim-related email notifications |
| Data Management | CSV imports and transform maps |
| Application Testing | Role impersonation and functional validation |

---

## Database Architecture

The application uses eight custom tables, integrated with native ServiceNow platform capabilities.

| Custom Table | Purpose |
|---|---|
| Campus Location | Campus locations and zones |
| Request Matrix | Service configuration and routing |
| Lost Item | Reported lost belongings |
| Found Item | Recovered items and custody information |
| Claim | Ownership claim lifecycle |
| Service Request Task | Campus service request processing |
| Match | Matching scores and explanations |
| Activity Log | Operational activity tracking |

The Claim and Service Request Task tables extend the native ServiceNow Task table.

```mermaid
flowchart TD
    A["Native Task Table"] -->|Extends| B["Claim"]
    A -->|Extends| C["Service Request Task"]

    D["Campus Location"] --> E["Lost Item"]
    D --> F["Found Item"]

    E --> G["Match"]
    F --> G

    G --> B
    H["Request Matrix"] --> C

    B --> I["Activity Log"]
    C --> I
```

---

## Workflow Automation

| Workflow | Functionality |
|---|---|
| Universal Service Flow | Configurable service routing, approvals and fulfillment |
| Claim & Match AI Enrichment | Smart matching and AI-assisted claim processing |
| 30-Day Unclaimed Escalation | Escalates items remaining unclaimed for the configured period |
| Weekly Loss Hotspot Digest | Generates periodic summaries of campus item-loss patterns |
| Nightly Re-Match | Configured scheduled re-evaluation of item matches; inactive in the last recorded configuration |

The automation layer reduces manual coordination between students, campus departments and authorized staff.

---

## Business Logic & Security

| Implementation | Responsibility |
|---|---|
| CampusLoopHandoverUtils | Secure handover code generation and supporting logic |
| Claim Approval Rules | Claim approval and item reservation |
| Claim Cancellation Rules | Controlled cancellation and related record updates |
| Handover Validation Rules | Server-side code verification |
| Claim Completion Rules | Final claim and item status updates |
| State Guard | Prevents unauthorized or invalid state transitions |
| Duplicate Claim Check | Prevents duplicate active claims |
| Access Control Lists | Restricts unauthorized record and field access |
| UI Policies | Controls service-specific form visibility and mandatory fields |

Sensitive ownership details, private identification information and internal custody information are protected through role-based access controls.

---

## Frontend & User Interfaces

```mermaid
flowchart TD
    A["CampusLoop Welcome Page"]

    A --> B["Student Portal"]
    A --> C["Staff Workspace"]
    A --> D["Admin Command Center"]

    B --> E["Campus Services"]
    B --> F["Lost and Found Reporting"]
    B --> G["My Claims and Requests"]

    C --> H["Claim Review"]
    C --> I["Custody Management"]
    C --> J["Service Request Management"]
    C --> K["Approvals"]

    D --> L["Operational Monitoring"]
    D --> M["Service and Claim Visibility"]
    D --> N["Administrative Dashboards"]
```

| Interface | Responsibilities |
|---|---|
| Student Portal | Report items, submit requests and claims, track status |
| Staff Workspace | Review claims, manage custody and process service requests |
| Approvals Dashboard | Display assigned approval records |
| Admin Command Center | Centralized administrative and operational visibility |
| QR Services Gateway | Convenient access to campus services |

---

## Technology Stack

| Category | Technologies |
|---|---|
| Application Platform | ServiceNow |
| Application Development | ServiceNow Studio, Scoped Applications |
| Artificial Intelligence | AI Agent Studio, Agentic AI, Now Assist |
| Programming | JavaScript, Glide API |
| Backend | Business Rules, Script Includes |
| Frontend | UI Builder, Record Producers, Client Scripts, UI Policies |
| Workflow Automation | Flow Designer, Workflow Studio |
| Database | ServiceNow Tables, References, Task Extensions, Database Indexes |
| Security | ACLs, Roles, Groups, Field-Level Security |
| Data Integration | Import Sets, Transform Maps, CSV |
| QR Integration | JavaScript, jQuery QR Code |
| Testing | User Impersonation, Functional Testing |

---

## Operational Benefits

- Centralized campus service accessibility
- Reduced dependency on manual paperwork
- Simplified departmental coordination
- Intelligent identification of potential item matches
- AI-assisted ownership claim review
- Improved protection of sensitive information
- Controlled and traceable item handover
- Transparent service request and claim tracking
- Configurable service routing and automation
- Improved administrative visibility

---

## Team HackHive

**BVC College of Engineering, Rajahmundry**

| Team Member | Role | Individual Contributions |
|---|---|---|
| Pedaprolu Sai Pranav | Team Lead & AI Developer | Solution architecture, project coordination, AI agent development and application integration |
| Kesanakurthi Mani Deepika | Backend & Security Developer | Database architecture, Business Rules, smart matching, ACLs and backend validation |
| Akula Bala Ayyappa Swami Naidu | Frontend & UI/UX Developer | UI Builder, student and staff interfaces, dashboards, navigation and QR integration |
| Konapakula Bhavani Vignesh | Workflow Automation Developer | Service workflows, approval routing, task automation, scheduled workflows and notifications |

---

## Technical Capabilities Demonstrated

This project demonstrates practical experience in:

- Enterprise application architecture and development
- Agentic AI integration and AI-assisted decision support
- ServiceNow scoped application development
- Relational database design and data management
- Server-side and client-side JavaScript development
- Business process and workflow automation
- Role-based security and privacy protection
- Enterprise UI/UX development
- Application integration and functional testing
- Collaborative software development

---

## Project Information

| Detail | Information |
|---|---|
| Project | CampusLoop |
| Team | HackHive |
| Institution | BVC College of Engineering, Rajahmundry |
| Event | HackNow — ServiceNow Hackathon in collaboration with TCS |
| Platform | ServiceNow |
| Domain | AI-Powered Enterprise Application Development |
| Application Type | Campus Service Management & Intelligent Lost and Found |

---

<div align="center">

### CampusLoop

**Connecting Students. Simplifying Services. Transforming Campus Operations.**

Developed by **Team HackHive**

</div>
