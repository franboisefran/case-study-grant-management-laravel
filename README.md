<p align="right">
  <strong>🇺🇸 English</strong> · <a href="./README.pt-BR.md">🇧🇷 Português</a>
</p>

![Architectural Case Study — Multi-Panel Grant Management Platform](./assets/cover.png)

# Case Study: Multi-Panel Institutional Grant, Proposal & Evaluation Platform

> **Confidentiality notice:** This repository is an architectural case study based on a production system built for an institutional environment. Due to intellectual property and confidentiality agreements, the source code remains private. This document outlines the engineering decisions, modular architecture, domain modeling, and technical challenges solved throughout development.

---

## 1. Context & Business Problem

Academic and research institutions manage dozens of funding calls, scholarship programs, and selection processes each semester across multiple stakeholders (administrators, legal teams, faculty coordinators, internal/external evaluators, and students). Decentralized workflows typically lead to audit gaps, incomplete submissions, bottlenecks in peer-review assignment, and manual overhead when consolidating rankings and official minutes.

This platform was architected to centralize the entire lifecycle of grant calls and projects within a single auditable ecosystem—from call publication and dynamic proposal submission to peer review, appeals handling, automated ranking, and post-approval team onboarding.

---

## 2. Tech Stack & Engineering Quality

| Layer | Technologies & Practices |
| :--- | :--- |
| **Core** | PHP 8.3 (`declare(strict_types=1)`), Laravel |
| **UI & Admin Panels** | Filament PHP (Multi-Panel), Livewire, Alpine.js, Tailwind CSS (TALL Stack) |
| **Dynamic Form Engine** | LaraZeus Bolt (extended with custom validation, conditional visibility, and progress tracking) |
| **Authorization & Feature Flags** | Spatie Laravel Permission, Filament Shield, Laravel Pennant |
| **Asynchronous Processing** | Laravel Horizon, Queues, Mailables, and Scheduled Artisan Commands |
| **Document Processing** | `Smalot\PdfParser` (automated PDF data extraction), automated PDF generation (homologation minutes, final rankings, IP-logged acceptance terms, and withdrawal terms), and Tiptap AST rendering |
| **Quality & CI/CD** | GitHub Actions running Larastan (PHPStan), Laravel Pint, Pest test suites (Unit, Feature, and Browser Flows), and Docker containerization |

---

## 3. Multi-Panel Architecture & Domain Separation

To prevent permission leakage and keep role-specific workflows decoupled, the application is structured into **4 isolated Filament panels**, governed by **Role-Based Access Control (RBAC)** across **8 user roles** and dynamically toggled via **Laravel Pennant** feature flags.

```mermaid
flowchart TB
    subgraph Panels["Multi-Panel Architecture (Filament + Pennant Feature Flags)"]
        direction LR
        Admin["Admin Panel<br/>(Managers, Legal, Planning, Analysts)"]
        Prof["Faculty Panel<br/>(Professors / Project Coordinators)"]
        Eval["Evaluator Panel<br/>(Internal & External Reviewers)"]
        Stud["Student Panel<br/>(Scholarship & Volunteer Applicants)"]
    end

    subgraph Core["Application Layer (Action-Oriented Architecture)"]
        Actions["Domain Actions & Concerns<br/>(Calls, Registrations, Evaluations, Classification, Appeals)"]
        Services["Domain Services<br/>(Formulas, PDFs, Parsing, Deadlines, Teams)"]
        Jobs["Async Queues (Laravel Horizon)<br/>(Notifications, Access Logs, Transactional Mail)"]
        Cron["Scheduled Commands<br/>(Call Status Transitions, Invitation Expiration)"]
    end

    Panels --> Actions
    Actions --> Services
    Actions --> Jobs
    Cron --> Services
```

### Codebase Organization

Rather than bloating Models or Controllers, business logic is encapsulated through an Action- and Service-oriented architecture:

- `app/Actions/{Domain}/Domain/`: Pure domain logic, cohesive Traits/Concerns, immutable `readonly` DTOs, and helpers.
- `app/Actions/{Domain}/FilamentActions/`: UI adaptation layer (modals, slide-overs, form schemas, and user notifications).
- `app/Enums/`: 20+ PHP 8.3 Backed Enums implementing Filament UI contracts (`HasLabel`, `HasColor`, `HasIcon`) as the single source of truth for labels, colors, icons, and state transitions.

---

## 4. Domain Model (Entity-Relationship Diagram)

The relational schema isolates grant configuration, dynamic form responses, peer-review scoring, appeals auditing, and post-approval team allocation:

```mermaid
erDiagram
    USERS ||--o{ REGISTRATIONS : "submits (coordinator)"
    USERS ||--o{ EVALUATOR_INVITATIONS : "receives"
    USERS ||--o{ EVALUATIONS : "performs"
    USERS ||--o{ TEAM_MEMBERS : "participates"

    CALLS ||--o{ REGISTRATIONS : "receives"
    CALLS ||--o{ EVALUATOR_INVITATIONS : "invites committee"
    CALLS }o--|| EVALUATION_TEMPLATES : "uses scoring model"
    CALLS }o--|| DYNAMIC_FORMS : "defines proposal form"

    EVALUATION_TEMPLATES ||--o{ EVALUATION_CRITERIA : "contains"

    REGISTRATIONS ||--o{ APPEALS : "has contestations"
    REGISTRATIONS ||--o{ EVALUATIONS : "evaluated by"
    REGISTRATIONS ||--o{ TEAM_MEMBERS : "allocates team"
    REGISTRATIONS ||--o| FORM_RESPONSES : "stores dynamic answers"

    USERS {
        bigint id PK
        string name
        string email
        json knowledge_areas
        int proposals_limit
        boolean is_external
    }

    CALLS {
        bigint id PK
        string title
        string status
        string process_type
        int scholarship_quota
        string scoring_formula
        datetime starts_at
        datetime ends_at
    }

    REGISTRATIONS {
        bigint id PK
        bigint call_id FK
        bigint user_id FK
        string protocol_number
        string status
        decimal final_score
        int ranking_position
    }

    APPEALS {
        bigint id PK
        bigint registration_id FK
        string protocol_number
        string status
        text justification
        text decision_notes
    }

    EVALUATOR_INVITATIONS {
        bigint id PK
        bigint call_id FK
        bigint evaluator_id FK
        string status
        string accepted_ip_address
        datetime accepted_at
        datetime expires_at
    }

    EVALUATIONS {
        bigint id PK
        bigint registration_id FK
        bigint evaluator_id FK
        json criteria_scores
        decimal calculated_score
        text feedback
        string status
    }

    EVALUATION_TEMPLATES {
        bigint id PK
        string name
        string formula_expression
    }

    EVALUATION_CRITERIA {
        bigint id PK
        bigint template_id FK
        string label
        decimal max_score
        decimal weight
    }

    TEAM_MEMBERS {
        bigint id PK
        bigint registration_id FK
        bigint user_id FK
        string role
        string bond_type
        string approval_status
    }

    DYNAMIC_FORMS {
        bigint id PK
        string name
        json schema
    }

    FORM_RESPONSES {
        bigint id PK
        bigint registration_id FK
        json answers
    }
```

---

## 5. Registration & Appeals Lifecycle (State Machine)

Proposal submissions enforce real-time completeness checks, automatic protocol generation, and a fully auditable appeals history:

```mermaid
stateDiagram-v2
    [*] --> DRAFT: Creation / Partial Save
    DRAFT --> SUBMITTED: Completeness Validation + Protocol
    SUBMITTED --> APPROVED: Homologation (Manager)
    SUBMITTED --> REJECTED: Rejection with Justification
    APPROVED --> IN_ANALYSIS: Evaluator Assignment
    IN_ANALYSIS --> OPEN: Final Classification & Approval
    IN_ANALYSIS --> REJECTED: Post-Review Rejection
    REJECTED --> IN_REVIEW: Appeal Submitted (Protocol)
    IN_REVIEW --> IN_ANALYSIS: Appeal Granted
    IN_REVIEW --> REJECTED: Appeal Denied
    OPEN --> [*]: Team Management & Execution
```

---

## 6. Key Engineering Challenges & Solutions

### 1. Automated Data Extraction from Call PDFs
- **Challenge:** Managers had to manually re-enter extensive metadata (title, subtitle, call type, scholarship quotas, and descriptions) after uploading an official PDF notice.
- **Solution:** Built an extraction pipeline (`ExtractOpeningDocument` → `FilterExtractedData` → `ExtractPdfDataAction`) using `Smalot\PdfParser` and prioritized regex heuristics to parse, normalize, and pre-fill reactive form fields without overwriting user-edited values.

### 2. Dynamic Multi-Step Forms with Real-Time Completion Tracking
- **Challenge:** Each call defines its own custom questions and required attachments, requiring a flexible form engine that allows partial draft saving while blocking incomplete final submissions.
- **Solution:** Extended LaraZeus Bolt inside a vertical multi-tab wizard. Implemented custom evaluators for conditional field visibility (`EvaluateBoltFieldVisibility`) and per-tab completion (`EvaluateBoltTabCompletion`)—including JSON/AST inspection for Tiptap rich-text editors—updating completion indicators in real time and persisting responses/attachments atomically via batch upsert transactions.

### 3. Committee Governance, Evaluator Distribution & Dynamic Scoring Formulas
- **Challenge:** Ensuring unbiased peer review, internal/external committee balance, workload caps per reviewer, and customizable scoring formulas across different calls.
- **Solution:**
  - **Committee Balance Warnings:** Automated checks alerting managers when minimum quorum or internal/external affiliation balance is not met.
  - **Manual & Randomized Assignment:** Filters eligible reviewers by JSON-stored knowledge areas while enforcing individual workload limits (`proposals_limit`).
  - **Legal Auditability:** Captures timestamps and IP addresses (`accepted_ip_address`) upon invitation acceptance, expires overdue invitations via scheduled commands, and automatically generates PDF Withdrawal Terms when a reviewer is removed from a committee.
  - **Configurable Scoring Engine:** Supports custom evaluation templates, weighted criteria, and validated mathematical formulas (`EvaluationFormulaValidationService`) feeding directly into the classification screen and official PDF exports.

### 4. Post-Approval Team Management & Scholarship Quota Enforcement
- **Challenge:** Once approved, coordinators must assemble faculty and student teams while respecting each call's scholarship cap and collecting call-specific student documentation.
- **Solution:** Built a student application and team management workflow featuring automated bond resolution (`ResolveStudentBondForTeamAction`, dynamically assigning scholarship vs. volunteer status based on remaining slots), dynamic per-call document uploads, and individual manager approval/rejection flows with reason tracking.

### 5. Lifecycle Automation & Queue Performance
- **Challenge:** Keeping call statuses synchronized with multi-stage schedules and sending bulk invitations/notifications without blocking HTTP requests.
- **Solution:** Offloaded transactional emails, status notifications, and access logging to Laravel Horizon queues, paired with scheduled Artisan commands (`calls:update-statuses` and `invitations:expire`) to maintain autonomous state consistency.

---

## 7. Code Governance & CI Pipeline

Every pull request is validated through a GitHub Actions workflow (`.github/workflows/laravel.yml`) enforcing production standards:

- **Static Analysis:** Strict type and contract verification via Larastan (PHPStan).
- **Code Style:** Automated formatting enforcement with Laravel Pint.
- **Automated Testing:** Pest test suite covering authentication flows, Filament resources, and end-to-end browser interactions.
