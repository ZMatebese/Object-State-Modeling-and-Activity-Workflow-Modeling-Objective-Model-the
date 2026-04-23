# State Transition Diagrams
## RPL (Recognition of Prior Learning) Application System

**Author:** Matebese Zola
**Date:** March 2026
**Assignment:** Assignment 8 — Object State Modeling and Activity Workflow Modeling

---

## Table of Contents
1. [RPL Application](#1-rpl-application)
2. [User Account](#2-user-account)
3. [Supporting Document](#3-supporting-document)
4. [Notification](#4-notification)
5. [Assessment Decision](#5-assessment-decision)
6. [Additional Information Request](#6-additional-information-request)
7. [Academic Module (RPL Config)](#7-academic-module-rpl-config)
8. [Audit Log Entry](#8-audit-log-entry)

---

## 1. RPL Application

```mermaid
stateDiagram-v2
    [*] --> Draft : Student begins application

    Draft --> Submitted : Student submits form\n[all required fields complete\nand documents uploaded]
    Draft --> Abandoned : Student closes form\nwithout submitting

    Submitted --> UnderReview : Assessor opens application
    Submitted --> Withdrawn : Student withdraws\nbefore review begins

    UnderReview --> AdditionalInfoRequired : Assessor requests\nmore evidence
    UnderReview --> Approved : Assessor approves\n[evidence sufficient]
    UnderReview --> Rejected : Assessor rejects\n[evidence insufficient]

    AdditionalInfoRequired --> UnderReview : Student uploads\nadditional documents
    AdditionalInfoRequired --> Closed : Student fails to respond\nbefore deadline

    Approved --> [*]
    Rejected --> Draft : Student reapplies\n[waiting period has elapsed]
    Withdrawn --> [*]
    Abandoned --> [*]
    Closed --> [*]
```

### Explanation

**Key States:**
| State | Meaning |
|-------|---------|
| `Draft` | Application started but not yet submitted. Student is filling in the form. |
| `Submitted` | Student has submitted the completed form and documents. Awaiting assessor pickup. |
| `UnderReview` | An assessor has opened and is actively reviewing the application. |
| `AdditionalInfoRequired` | Assessor has flagged that more evidence is needed from the student. |
| `Approved` | Assessor has formally approved the RPL application. |
| `Rejected` | Assessor has formally rejected the application with a recorded rationale. |
| `Withdrawn` | Student withdrew their application before it was reviewed. |
| `Abandoned` | Student started but never submitted the application. |
| `Closed` | Application closed due to student's failure to respond to information request by deadline. |

**Key Transitions:**
- `Draft → Submitted` is guarded: all required fields must be complete and at least one document uploaded (FR-02).
- `Submitted → UnderReview` is triggered automatically when an assessor opens the application, updating the timestamp and assessor ID.
- `Rejected → Draft` is guarded: the configured waiting period must have elapsed before reapplication is allowed (FR-03).
- `AdditionalInfoRequired → Closed` is triggered by the system automatically when the response deadline passes without student action (FR-06).

**Requirement Mapping:**
| Transition | Linked Requirement |
|------------|-------------------|
| Draft → Submitted | FR-02 (Application submission) |
| Submitted → Submitted (duplicate blocked) | FR-03 (Duplicate prevention) |
| UnderReview → AdditionalInfoRequired | FR-06 (Request additional info) |
| UnderReview → Approved / Rejected | FR-05 (Assessor review and decision) |
| Any state → notification triggered | FR-08 (Automated notifications) |

---

## 2. User Account

```mermaid
stateDiagram-v2
    [*] --> Registered : User completes registration form

    Registered --> PendingVerification : System sends verification email
    PendingVerification --> Active : User clicks verification link\n[within 24 hours]
    PendingVerification --> Expired : Verification link expires\n[24 hours elapsed]

    Expired --> PendingVerification : User requests new\nverification email

    Active --> Locked : 5 consecutive failed\nlogin attempts
    Active --> Deactivated : IT Admin deactivates account\n[user leaves institution]
    Active --> Active : User updates profile\nor changes password

    Locked --> Active : User clicks unlock link\nin email
    Locked --> Deactivated : IT Admin deactivates\nlocked account

    Deactivated --> Active : IT Admin reactivates account\n[valid reason provided]
    Deactivated --> [*] : Account permanently deleted\nafter data retention period
```

### Explanation

**Key States:**
| State | Meaning |
|-------|---------|
| `Registered` | Account record created in the database but email not yet verified. |
| `PendingVerification` | Verification email sent; account not yet usable. |
| `Active` | Fully verified and usable account. |
| `Locked` | Temporarily locked after repeated failed login attempts. |
| `Expired` | Verification link expired before the user clicked it. |
| `Deactivated` | Account disabled by IT Admin. User cannot log in. |

**Key Transitions:**
- `PendingVerification → Active` is guarded: verification link must be clicked within 24 hours (FR-01).
- `Active → Locked` is triggered after exactly 5 consecutive failed login attempts (FR-01, NFR-SEC02).
- `Deactivated → [*]` (deletion) is triggered after the data retention period per POPIA/GDPR compliance (NFR-SEC03).

**Requirement Mapping:** FR-01, FR-11, NFR-SEC01, NFR-SEC02, NFR-SEC03

---

## 3. Supporting Document

```mermaid
stateDiagram-v2
    [*] --> Uploading : Student selects file for upload

    Uploading --> ValidationFailed : File fails validation\n[wrong type or exceeds 10MB]
    Uploading --> Stored : File passes validation\nand upload completes

    ValidationFailed --> [*] : Student dismissed error

    Stored --> LinkedToApplication : Document linked to\nstudent's application
    Stored --> Orphaned : Application abandoned\nbefore submission

    LinkedToApplication --> UnderReview : Assessor opens\napplication for review
    LinkedToApplication --> Deleted : Application withdrawn\nbefore review

    UnderReview --> Reviewed : Assessor marks document\nas reviewed
    Reviewed --> [*]
    Orphaned --> [*] : System purges after\nconfigured retention period
    Deleted --> [*]
```

### Explanation

**Key States:**
| State | Meaning |
|-------|---------|
| `Uploading` | File is being transferred from student's device to the server. |
| `ValidationFailed` | File rejected due to unsupported type or size exceeding 10MB. |
| `Stored` | File successfully stored on the server, encrypted at rest. |
| `LinkedToApplication` | File formally attached to the student's RPL application. |
| `UnderReview` | Assessor is viewing the document as part of their review. |
| `Reviewed` | Assessor has viewed and considered the document in their assessment. |
| `Orphaned` | File uploaded but application never submitted; flagged for cleanup. |

**Requirement Mapping:** FR-02 (document upload), NFR-SEC01 (AES-256 encryption at rest), NFR-P02 (upload speed ≤5s)

---

## 4. Notification

```mermaid
stateDiagram-v2
    [*] --> Queued : Triggering event occurs\n(status change, decision, request)

    Queued --> Sending : Notification service\npicks up the message

    Sending --> Delivered : Email/in-app notification\nsuccessfully delivered
    Sending --> Failed : Delivery attempt fails\n(invalid email / service error)

    Failed --> Retrying : System retries delivery\n[up to 3 attempts]
    Retrying --> Delivered : Retry succeeds
    Retrying --> PermanentlyFailed : All retry attempts\nexhausted

    Delivered --> Read : User opens notification
    Delivered --> Unread : Notification sits\nunopened

    Read --> [*]
    Unread --> [*] : Notification expires\nafter 30 days
    PermanentlyFailed --> Logged : Failure recorded\nin audit log
    Logged --> [*]
```

### Explanation

**Key States:** `Queued`, `Sending`, `Delivered`, `Failed`, `Retrying`, `PermanentlyFailed`, `Read`, `Unread`

**Key Transitions:**
- Notifications enter `Queued` on any application lifecycle event (FR-08).
- `Sending → Delivered` must complete within 2 minutes of the triggering event (FR-08 acceptance criteria).
- `Failed → Retrying` uses exponential backoff with a maximum of 3 retries before `PermanentlyFailed`.
- All failed delivery attempts are recorded in the audit log (FR-10).

**Requirement Mapping:** FR-08 (automated notifications), FR-10 (audit trail)

---

## 5. Assessment Decision

```mermaid
stateDiagram-v2
    [*] --> Pending : Assessor opens application\nfor review

    Pending --> InProgress : Assessor begins\nadding notes

    InProgress --> AwaitingMoreInfo : Assessor triggers\nadditional info request

    AwaitingMoreInfo --> InProgress : Student submits\nadditional documents

    InProgress --> Submitted : Assessor submits\nfinal decision\n[rationale provided]

    Submitted --> Recorded : System timestamps\nand persists decision

    Recorded --> [*] : Decision is final\nand immutable
```

### Explanation

**Key States:**
| State | Meaning |
|-------|---------|
| `Pending` | Decision process initiated but no notes or action taken yet. |
| `InProgress` | Assessor is actively reviewing and taking notes. |
| `AwaitingMoreInfo` | Assessment paused, waiting for student to supply more evidence. |
| `Submitted` | Assessor has submitted their Approve or Reject decision. |
| `Recorded` | Decision is permanently stored with timestamp and assessor ID. |

**Key Transitions:**
- `InProgress → Submitted` is guarded: a non-empty rationale is mandatory (FR-05 acceptance criteria).
- `Recorded → [*]`: once recorded, decisions are immutable. No assessor can modify a submitted decision (FR-05).
- Only the Registrar can escalate for re-review via a separate administrative process.

**Requirement Mapping:** FR-05, FR-10

---

## 6. Additional Information Request

```mermaid
stateDiagram-v2
    [*] --> Drafted : Assessor begins writing\nthe information request

    Drafted --> Sent : Assessor submits request\n[request text is not empty]

    Sent --> Acknowledged : Student opens\nthe request notification

    Acknowledged --> Responded : Student uploads\nadditional documents

    Responded --> Closed : Assessor resumes\nreview with new documents

    Sent --> Overdue : Response deadline\npasses without student action

    Overdue --> Escalated : System notifies\nRegistrar and Assessor

    Escalated --> Extended : Registrar grants\ndeadline extension
    Escalated --> ApplicationClosed : Registrar decides\nto close application

    Extended --> Responded : Student responds\nwithin extended deadline
    Extended --> ApplicationClosed : Extended deadline\nalso passes

    Closed --> [*]
    ApplicationClosed --> [*]
```

### Explanation

**Key States:** `Drafted`, `Sent`, `Acknowledged`, `Responded`, `Overdue`, `Escalated`, `Extended`, `Closed`, `ApplicationClosed`

**Key Transitions:**
- `Drafted → Sent` is guarded: request text must not be empty (FR-06).
- `Sent → Overdue` is triggered automatically by the system when the configured deadline elapses (FR-06).
- `Overdue → Escalated` brings in the Registrar, ensuring institutional oversight of stalled applications.

**Requirement Mapping:** FR-06, FR-08, FR-10

---

## 7. Academic Module (RPL Config)

```mermaid
stateDiagram-v2
    [*] --> Created : Admin creates\nnew module entry

    Created --> Active : Admin activates module\nfor current academic period

    Active --> Suspended : Admin temporarily\nsuspends module\n[e.g. curriculum review]

    Suspended --> Active : Admin reactivates\nmodule

    Active --> Archived : Academic period ends\nor module discontinued

    Archived --> Active : Module reinstated\nfor new period\n[admin decision]

    Archived --> [*] : Module permanently\ndeleted after retention period
```

### Explanation

**Key States:** `Created`, `Active`, `Suspended`, `Archived`

**Key Transitions:**
- Only `Active` modules appear in the student application form (FR-07).
- `Active → Suspended` allows institutions to temporarily pause a module without deleting its configuration.
- `Active → Archived` is triggered at the end of an academic period.
- `Archived → Active` supports module reinstatement without requiring re-entry of configuration data.

**Requirement Mapping:** FR-07 (admin workflow configuration)

---

## 8. Audit Log Entry

```mermaid
stateDiagram-v2
    [*] --> Generated : System action triggers\nlog entry creation

    Generated --> Persisted : Entry written to\ntamper-proof log store\n[with timestamp and user ID]

    Persisted --> Accessible : Log available for\nauthorised review\n[Registrar, IT Admin, DPO]

    Accessible --> Archived : Retention period\nexceeds 12 months

    Archived --> PermanentlyRetained : Entry within\n5-year minimum retention window

    PermanentlyRetained --> Deleted : 5-year retention\nperiod expires\n[POPIA/GDPR compliance]

    Deleted --> [*]
```

### Explanation

**Key States:** `Generated`, `Persisted`, `Accessible`, `Archived`, `PermanentlyRetained`, `Deleted`

**Key Design Decisions:**
- Log entries are **never editable** after `Persisted` — immutability is enforced at the database level (FR-10).
- Access is role-restricted: only Registrar, IT Admin, and DPO can reach `Accessible` state (FR-11).
- `Deleted` only occurs after the 5-year minimum retention period (NFR-SEC03, POPIA compliance).

**Requirement Mapping:** FR-10, FR-11, NFR-SEC03

---

*Document prepared for Assignment 8 — RPL Application System*
*Author: Matebese Zola | March 2026*
