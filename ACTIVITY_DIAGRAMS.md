# Activity Diagrams
## RPL (Recognition of Prior Learning) Application System

**Author:** Matebese Zola 
**Date:** March 2026
**Assignment:** Assignment 8 — Object State Modeling and Activity Workflow Modeling

---

## Table of Contents
1. [User Registration and Email Verification](#1-user-registration-and-email-verification)
2. [RPL Application Submission](#2-rpl-application-submission)
3. [Duplicate Application Prevention](#3-duplicate-application-prevention)
4. [Assessor Application Review and Decision](#4-assessor-application-review-and-decision)
5. [Request for Additional Information](#5-request-for-additional-information)
6. [Application Status Tracking and Notification](#6-application-status-tracking-and-notification)
7. [Admin Module Configuration](#7-admin-module-configuration)
8. [Report Generation](#8-report-generation)

---

## 1. User Registration and Email Verification

```mermaid
flowchart TD
    Start([Start]) --> A[Student navigates to registration page]

    subgraph Student
        A --> B[Enter institutional email, name, password]
        B --> C{Fields valid?}
        C -- No --> D[Display validation errors]
        D --> B
        C -- Yes --> E[Submit registration form]
    end

    subgraph System
        E --> F{Email already registered?}
        F -- Yes --> G[Display: Account already exists\nRedirect to login]
        G --> End1([End])
        F -- No --> H[Hash password with bcrypt]
        H --> I[Create user record in database\nStatus: PendingVerification]
        I --> J[Generate email verification token]
        J --> K[Send verification email\nwith token link]
    end

    subgraph Student2[Student]
        K --> L[Student opens email and\nclicks verification link]
        L --> M{Token valid\nand not expired?}
    end

    subgraph System2[System]
        M -- No --> N[Display: Link expired\nOffer to resend]
        N --> O[Student requests new link]
        O --> J
        M -- Yes --> P[Set account status to Active]
        P --> Q[Log account activation\nin audit trail]
        Q --> R[Redirect student to login page]
    end

    R --> End2([End])
```

### Explanation

**Actors / Swimlanes:** Student, System

**Key Decision Points:**
- `Fields valid?` — validates email format, password complexity, and non-empty name before any server call.
- `Email already registered?` — prevents creation of duplicate accounts for the same institutional email.
- `Token valid and not expired?` — tokens expire after 24 hours, protecting against stale verification links.

**Parallel Actions:** None in this workflow — steps are sequential to ensure data integrity at each stage.

**Stakeholder Concern Addressed:** Students need a secure, self-service registration process (FR-01). The email verification step ensures only institutional email holders can access the system (NFR-SEC02). The duplicate email check directly addresses the IT Admin's concern about account integrity (FR-11).

**Linked Requirements:** FR-01, FR-11, NFR-SEC01, NFR-SEC02
**Linked User Stories:** US-001 | **Sprint Tasks:** T-003, T-004, T-005

---

## 2. RPL Application Submission

```mermaid
flowchart TD
    Start([Start]) --> A[Student logs in and\nnavigates to New Application]

    subgraph Student
        A --> B[Select module / qualification\nto apply for]
    end

    subgraph System
        B --> C{Active applications exist\nfor this module?}
        C -- Yes --> D[Block submission\nDisplay duplicate warning\nLink to existing application]
        D --> End1([End])
        C -- No --> E[Display application form]
    end

    subgraph Student2[Student]
        E --> F[Complete all required fields:\npersonal details, prior learning description,\ninstitution of prior learning]
        F --> G[Upload supporting documents]
        G --> H{All fields complete\nand documents uploaded?}
        H -- No --> I[Display field-level\nvalidation errors]
        I --> F
        H -- Yes --> J[Review summary screen]
        J --> K[Click Submit Application]
    end

    subgraph System2[System]
        K --> L[Validate submission server-side]
        L --> M[Save application to database\nStatus: Submitted]
        M --> N[Generate unique\nreference number]
        N --> O[Send confirmation email\nwith reference number]
        N --> P[Create audit log entry:\nApplication Submitted]
    end

    O --> Q[Student redirected to dashboard\nApplication visible with status: Submitted]
    P --> Q
    Q --> End2([End])
```

### Explanation

**Actors / Swimlanes:** Student, System

**Key Decision Points:**
- `Active applications exist for this module?` — the duplicate check (UC14) is executed at module selection, before the student fills in the form, preventing wasted effort.
- `All fields complete and documents uploaded?` — client-side and server-side validation both enforced.

**Parallel Actions:** `Send confirmation email` and `Create audit log entry` execute concurrently after the application is saved — neither depends on the other, and both must complete before the user is redirected.

**Stakeholder Concern Addressed:** This workflow directly replaces the paper-based application process (Student pain point, Assignment 4). The parallel email + audit log actions ensure the student is informed and the record is traceable simultaneously, meeting both FR-08 and FR-10 without adding latency.

**Linked Requirements:** FR-02, FR-03, FR-08, FR-10
**Linked User Stories:** US-002, US-003 | **Sprint Tasks:** T-008, T-009, T-010, T-011, T-012

---

## 3. Duplicate Application Prevention

```mermaid
flowchart TD
    Start([Start]) --> A[Student selects module\nin application form]

    subgraph System
        A --> B[Query database:\nSELECT applications WHERE\nstudent_id = X AND module_id = Y\nAND status NOT IN Rejected, Withdrawn, Closed]
        B --> C{Active application\nfound?}
        C -- Yes --> D[Block form progression]
        D --> E[Display warning:\nDuplicate application detected]
        E --> F[Show link to\nexisting application]
        F --> End1([End — student\ncannot proceed])
        C -- No --> G{Rejected application\nfound within\nwaiting period?}
        G -- Yes --> H[Display:\nReapplication not yet permitted\nShow eligible date]
        H --> End2([End — student\ncannot proceed yet])
        G -- No --> I[Allow form to proceed]
    end

    subgraph Student
        I --> J[Continue completing\napplication form]
    end

    J --> End3([End — application\nproceeds normally])
```

### Explanation

**Actors / Swimlanes:** System (automated), Student

**Key Decision Points:**
- `Active application found?` — checks for any non-terminal application status for the same student + module combination.
- `Rejected application within waiting period?` — allows reapplication after the configured waiting period (admin-configurable per institution).

**Stakeholder Concern Addressed:** This workflow directly addresses one of the primary pain points identified in Assignment 4 — the risk of students accidentally or deliberately applying twice, creating administrative overhead for assessors and registrars. By executing the check at module selection (before form completion), the system saves the student time and prevents invalid data from entering the database.

**Linked Requirements:** FR-03
**Linked User Stories:** US-003 | **Sprint Tasks:** T-012, T-013

---

## 4. Assessor Application Review and Decision

```mermaid
flowchart TD
    Start([Start]) --> A[Assessor logs in and\nopens Application Queue]

    subgraph Assessor
        A --> B[Select application\nfrom queue]
    end

    subgraph System
        B --> C[Update application status\nto: Under Review\nRecord assessor ID and timestamp]
        C --> D[Display: student details,\nprior learning description,\nuploaded documents]
    end

    subgraph Assessor2[Assessor]
        D --> E[Review all documents\nand evidence]
        E --> F[Add assessment notes]
        F --> G{Decision?}
        G -- Request More Info --> H[Complete additional\ninfo request — UC7]
        H --> Wait[Wait for student response]
        Wait --> E
        G -- Approve --> I[Enter approval rationale]
        G -- Reject --> J[Enter rejection rationale]
    end

    subgraph System2[System]
        I --> K[Set status: Approved\nTimestamp + assessor ID recorded]
        J --> L[Set status: Rejected\nTimestamp + assessor ID recorded]
        K --> M[Send approval notification\nto student]
        L --> N[Send rejection notification\nwith rationale to student]
        K --> O[Create audit log entry]
        L --> O
    end

    M --> End([End])
    N --> End
    O --> End
```

### Explanation

**Actors / Swimlanes:** Assessor, System

**Key Decision Points:**
- `Decision?` — three branches: Request More Info (triggers UC7), Approve, or Reject. Each branch requires a non-empty rationale before proceeding.

**Parallel Actions:** After a decision is recorded, `Send notification to student` and `Create audit log entry` execute concurrently — the student is informed at the same time as the record is made permanent.

**Stakeholder Concern Addressed:** Assessors need a structured, centralised workflow to manage their application queue efficiently (FR-05). The parallel notification and audit logging ensure that no decision goes unrecorded or uncommunicated. The mandatory rationale field protects institutional accountability.

**Linked Requirements:** FR-05, FR-08, FR-10
**Linked User Stories:** US-005, US-008 | **Sprint Tasks:** T-016 (test coverage)

---

## 5. Request for Additional Information

```mermaid
flowchart TD
    Start([Start]) --> A[Assessor selects:\nRequest Additional Information]

    subgraph Assessor
        A --> B[Enter specific\ninformation request text]
        B --> C{Request text\nnot empty?}
        C -- No --> D[System displays:\nRequest text required]
        D --> B
        C -- Yes --> E[Submit request]
    end

    subgraph System
        E --> F[Update application status:\nAdditional Information Required]
        F --> G[Set response deadline\nbased on admin configuration]
        G --> H[Send email + in-app\nnotification to student]
        H --> I[Log request in audit trail]
        I --> J[Start deadline countdown timer]
    end

    subgraph Student
        J --> K{Student responds\nbefore deadline?}
        K -- Yes --> L[Student uploads\nadditional documents]
    end

    subgraph System2[System]
        L --> M[Link new documents\nto application]
        M --> N[Update status:\nBack to Under Review]
        N --> O[Notify assessor:\nStudent has responded]
    end

    subgraph DeadlineExpiry[System — Deadline Monitor]
        K -- No --> P[System detects\ndeadline passed]
        P --> Q[Update application status: Closed]
        Q --> R[Notify Assessor and\nRegistrar of closure]
        R --> S[Log closure in audit trail]
    end

    O --> End1([End — Review resumes])
    S --> End2([End — Application closed])
```

### Explanation

**Actors / Swimlanes:** Assessor, System, Student, System — Deadline Monitor

**Key Decision Points:**
- `Request text not empty?` — prevents assessors from sending blank requests that give students no actionable guidance.
- `Student responds before deadline?` — the deadline monitor runs as a background system process.

**Parallel Actions:** `Send email notification` and `Log request in audit trail` execute concurrently after the request is submitted.

**Stakeholder Concern Addressed:** This workflow addresses the assessor's need to gather complete evidence without rejecting applications prematurely (FR-06). The deadline monitor protects the assessor and institution from applications that stall indefinitely, a key concern of the Registrar (Assignment 4).

**Linked Requirements:** FR-06, FR-08, FR-10
**Linked User Stories:** US-006 | **Sprint Tasks:** T-016

---

## 6. Application Status Tracking and Notification

```mermaid
flowchart TD
    Start([Start]) --> A[Application status\nchanges in database]

    subgraph System
        A --> B[Notification service\ndetects status change event]
        B --> C[Queue in-app notification\nfor student]
        B --> D[Queue email notification\nfor student]
        C --> E[Deliver in-app notification\nto student dashboard]
        D --> F[Deliver email\nto student inbox]
        E --> G{Delivered\nwithin 2 minutes?}
        F --> G
        G -- No --> H[Retry delivery\nup to 3 attempts]
        H --> I{Retry\nsucceeded?}
        I -- No --> J[Log permanent failure\nin audit trail]
        I -- Yes --> K[Mark notification delivered]
        G -- Yes --> K
    end

    subgraph Student
        K --> L[Student views dashboard]
        L --> M[Student sees updated\napplication status]
        M --> N[Student clicks application\nfor full status history]
    end

    N --> End([End])
    J --> End
```

### Explanation

**Actors / Swimlanes:** System, Student

**Key Decision Points:**
- `Delivered within 2 minutes?` — enforces the acceptance criteria of FR-08.
- `Retry succeeded?` — determines whether failure is logged as permanent (FR-10).

**Parallel Actions:** In-app notification and email notification are dispatched concurrently — the student receives both channels simultaneously without one blocking the other.

**Stakeholder Concern Addressed:** Real-time status visibility was one of the top student pain points in Assignment 4. The parallel dual-channel notification ensures students are informed even if they are not actively logged in. The retry mechanism and permanent failure logging address the Registrar's need for reliable communication records (FR-10).

**Linked Requirements:** FR-04, FR-08, FR-10
**Linked User Stories:** US-004, US-012 | **Sprint Tasks:** T-014, T-015

---

## 7. Admin Module Configuration

```mermaid
flowchart TD
    Start([Start]) --> A[Institution Admin logs in\nand navigates to\nWorkflow Configuration]

    subgraph Admin
        A --> B{Action?}
        B -- Add new module --> C[Enter module name,\ncode, and academic period]
        B -- Edit existing --> D[Select module\nfrom list]
        B -- Deactivate module --> E[Select module\nand confirm deactivation]
    end

    subgraph System
        C --> F{Module code\nalready exists?}
        F -- Yes --> G[Display: Module code\nalready in use]
        G --> C
        F -- No --> H[Save new module\nStatus: Active]
        H --> I[Module immediately available\nin student application form]

        D --> J[Load existing\nmodule data into form]
        J --> K[Admin updates fields]
        K --> L[Save changes]
        L --> M[Changes reflected immediately\nno restart required]

        E --> N{Active applications\nexist for this module?}
        N -- Yes --> O[Display warning:\nActive applications exist\nConfirm deactivation?]
        O -- Cancel --> End1([End])
        O -- Confirm --> P[Set module status:\nSuspended]
        N -- No --> P
        P --> Q[Module removed from\nstudent application form]
    end

    I --> R[Log configuration change\nin audit trail]
    M --> R
    Q --> R
    R --> End2([End])
```

### Explanation

**Actors / Swimlanes:** Admin, System

**Key Decision Points:**
- `Module code already exists?` — prevents duplicate module entries that would confuse students and assessors.
- `Active applications exist for this module?` — warns admin before deactivating a module that has applications in progress, protecting data integrity.

**Stakeholder Concern Addressed:** Institution Administrators need to configure the system without developer involvement (FR-07). The `no restart required` design decision ensures configuration changes are live immediately, addressing the Admin's concern about operational agility.

**Linked Requirements:** FR-07, FR-10
**Linked User Stories:** US-011 | **Sprint Tasks:** T-002 (schema supports this)

---

## 8. Report Generation

```mermaid
flowchart TD
    Start([Start]) --> A[Registrar logs in\nand navigates to Reports]

    subgraph Registrar
        A --> B[Select report type:\nApplication Summary / Outcomes / Processing Times]
        B --> C[Set date range\nand filters e.g. programme, status]
        C --> D[Click Generate Report]
    end

    subgraph System
        D --> E[Validate date range\nand filter parameters]
        E --> F{Parameters\nvalid?}
        F -- No --> G[Display validation error\ne.g. end date before start date]
        G --> C
        F -- Yes --> H[Query database\nwith filters applied]
        H --> I[Aggregate statistics:\ntotal applications, approval rate,\nrejection rate, avg processing time]
        I --> J[Render report\non dashboard]
        J --> K{Report generated\nwithin 5 seconds?}
        K -- No --> L[Display timeout error\nSuggest narrowing date range]
        L --> End1([End])
        K -- Yes --> M[Display report\nwith charts and tables]
    end

    subgraph Registrar2[Registrar]
        M --> N{Export required?}
        N -- CSV --> O[System generates\nCSV file download]
        N -- PDF --> P[System generates\nPDF file download]
        N -- No --> End2([End — viewed only])
    end

    O --> End3([End])
    P --> End3
```

### Explanation

**Actors / Swimlanes:** Registrar, System

**Key Decision Points:**
- `Parameters valid?` — catches common errors like reversed date ranges before hitting the database.
- `Report generated within 5 seconds?` — enforces the performance acceptance criteria of FR-09.
- `Export required?` — branches to CSV or PDF generation, or simply ends if the Registrar only needs to view the data on screen.

**Parallel Actions:** Chart rendering and table population execute concurrently within the report display step to minimise total load time.

**Stakeholder Concern Addressed:** The Registrar needs accurate, timely reports for compliance and institutional oversight (FR-09). The export options (CSV and PDF) address the Registrar's need to share reports with external stakeholders such as the Data Protection Officer or senior management without granting them system access.

**Linked Requirements:** FR-09, FR-10
**Linked User Stories:** US-007, US-008 | **Sprint Tasks:** deferred to Sprint 3

---

## Traceability Summary

| Diagram | Linked FR (A4) | Linked Use Case (A5) | Linked User Story (A6) |
|---------|---------------|----------------------|------------------------|
| Activity 1 — Registration | FR-01, FR-11 | UC1 | US-001, US-009 |
| Activity 2 — Application Submission | FR-02, FR-03, FR-08, FR-10 | UC2, UC3, UC14 | US-002, US-003 |
| Activity 3 — Duplicate Prevention | FR-03 | UC14 | US-003 |
| Activity 4 — Assessor Review | FR-05, FR-08, FR-10 | UC6, UC8 | US-005, US-008 |
| Activity 5 — Additional Info Request | FR-06, FR-08, FR-10 | UC7 | US-006 |
| Activity 6 — Status Tracking | FR-04, FR-08, FR-10 | UC4, UC5 | US-004, US-012 |
| Activity 7 — Admin Config | FR-07, FR-10 | UC10 | US-011 |
| Activity 8 — Report Generation | FR-09, FR-10 | — | US-007 |

---

*Document prepared for Assignment 8 — RPL Application System*
*Author: Boniface Kabaso | March 2026*
