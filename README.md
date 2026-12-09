# Demo Repo
# BuzzBoard | Social Media Campaign Planner & Approval Hub

A Salesforce Lightning application for centralized social media campaign planning, content approval, scheduling and engagement tracking.

**Platform:** Salesforce Developer Edition · **Project:** SkillWallet – Salesforce Platform Developer (Group Project) · **Evidence:** December 2026

## Project overview

BuzzBoard helps content teams coordinate posts across Instagram, LinkedIn, YouTube and X. It replaces fragmented planning and manual approval coordination with a shared workspace, role-based access, automated status transitions, reminders and reporting. Publishing to external platforms and entering engagement metrics remain manual activities.

## Key features

- Campaign management with objectives, budgets, date ranges and campaign managers.
- Platform-specific content records, media URLs, approval routing and scheduling.
- Manager approval and rejection, record locking, approval history and resubmission.
- Automatic scheduling, one-hour in-app reminders and daily campaign status automation.
- Status-based Kanban board and a dedicated Lightning Home page.
- Custom **Today's Scheduled Posts** Lightning Web Component (LWC).
- Five operational reports and a role-aware dynamic analytics dashboard.

## Architecture and technology stack

| Layer | Salesforce implementation |
| --- | --- |
| Data | Custom objects, lookup relationships, custom fields, picklists, validation rules |
| Automation | Screen Flow, record-triggered Flow, schedule-triggered Flow, classic Approval Process, Custom Notifications |
| Security | Profiles, Permission Sets, Field-Level Security, Role Hierarchy, Organization-Wide Defaults, Sharing Rules |
| User interface | Lightning Experience, Lightning App Builder, page layouts, Kanban, LWC |
| Programmatic logic | Apex, SOQL, wired Apex retrieval, refreshApex, NavigationMixin |
| Analytics | Custom Report Type, Reports, Dynamic Dashboard |

The project uses a declarative-first approach: native Salesforce configuration handles most business requirements, while LWC and Apex provide the custom daily scheduling experience.

### Data model

```mermaid
erDiagram
    SOCIAL_MEDIA_CAMPAIGN ||--o{ SOCIAL_MEDIA_POST : contains
    USER ||--o{ SOCIAL_MEDIA_CAMPAIGN : manages
    USER ||--o{ SOCIAL_MEDIA_POST : owns
    USER o|--o{ SOCIAL_MEDIA_POST : approves
```

- `Social_Media_Campaign__c`: 6 custom fields for dates, budget, objective, manager and status.
- `Social_Media_Post__c`: 12 custom fields for campaign, platform, content, media, status, approver, dates and engagement.
- Required campaign lookup supports a one-to-many relationship. The approver lookup filters for active BuzzBoard Managers.
- Eight active validation rules protect date consistency, nonnegative metrics and budgets, approval eligibility and status changes.

### Post lifecycle

```mermaid
flowchart LR
    D[Draft] -->|Request Approval| R[In Review]
    R -->|Manager approves| A[Approved]
    R -->|Manager rejects| X[Rejected]
    X -->|Revise| D
    A -->|Scheduled date provided| S[Scheduled]
    S -->|Manual external publication and tracking| P[Published]
```

## Automation design

| Active flow | Purpose |
| --- | --- |
| BuzzBoard Approval Submission | Checks record ownership, Draft status and approver assignment before submission |
| Automatic Post Scheduling | Changes Approved posts to Scheduled when a scheduled date is provided and the entry conditions are met |
| Scheduled Post Reminder | Sends an in-app notification to the post owner one hour before the scheduled time |
| Campaign Status Automation | Evaluates campaign dates daily to update Planned, In Progress or Completed status; excludes Cancelled campaigns |
| BuzzBoard Post Approval Notifications | Notifies owners when post status changes to Approved or Rejected |

The classic approval process locks submitted records and sets In Review. Final approval or rejection unlocks the record and updates its status. Approval and rejection email alerts are configured; successful external email delivery was not established. In-app reminders were verified.

## Security model

| Role | Responsibilities and access |
| --- | --- |
| Administrator | System configuration, user management and troubleshooting |
| Content Creator | Read campaigns; create and revise permitted posts; submit for approval; read-only publishing metrics |
| Social Media Manager | Manage campaigns, review posts across owners, approve/reject, schedule and update publishing metrics |

Campaigns use Public Read Only internal defaults; posts use Private internal defaults. Role hierarchy, owner-based sharing rules, custom profiles and permission sets support separation of duties. Validation rules prevent creators from bypassing approval.

## Lightning application and Apex

The BuzzBoard Home page includes a welcome banner, workflow guide, custom daily scheduling component and embedded analytics. Navigation includes Home, Social Media Campaigns, Social Media Posts, Reports and Dashboards.

- LWC bundle: `buzzBoardScheduledPosts`
- Apex controller: `BuzzBoardPostController`
- Apex test class: `BuzzBoardPostControllerTest`
- The component displays daily post names, platform, scheduled time, status and summary counters, with a refresh control.

## Reports and dashboards

The deployed `BuzzBoard Campaigns with Posts` custom report type provides campaign and related post fields. The campaign status report uses the campaign report type so campaigns without posts are included.

The five reports are Post Status Overview, Platform-wise Posts, Campaign Performance, Social Media Engagement and Campaign Status Overview. The **BuzzBoard Analytics Dashboard** runs as the dashboard viewer so its results reflect record access.

## Testing and observed results

| Metric | Result |
| --- | --- |
| Apex unit tests | 2/2 passed (scheduled retrieval and empty result) |
| Controller line coverage | 100% (2/2 lines); not organization-wide coverage |
| Overall org coverage in captured result | 7% |
| Sample campaigns / posts | 4 / 7 |
| Creator-visible / Manager-visible posts | 4 / 7 |
| Sample likes / comments / shares | 370 / 50 / 55 |
| Sample impressions | 5,000 |

Evidence includes approval history, rejection and resubmission, in-app reminder receipt, unauthorized status-change validation, functional LWC output and role-based dashboards. Analytics figures are manually entered demonstration data, not live platform metrics.

## Project deliverables

All six submission artifacts are included in this repository. Open the links below to review the configuration evidence and demonstration video.

| # | Deliverable | File |
| --- | --- | --- |
| 01 | Object & Field Configuration | [PDF · 9 pages](Object%20%26%20Field%20Configuration/BuzzBoard_Deliverable_01_Object_and_Field_Configuration.pdf/BuzzBoard_Deliverable_01_Object_and_Field_Configuration.pdf) |
| 02 | Process Automation Artifacts | [PDF · 9 pages](Process%20Automation%20artifacts/BuzzBoard_Deliverable_02_Process_Automation_Artifacts%20%281%29.pdf/BuzzBoard_Deliverable_02_Process_Automation_Artifacts%2520%25281%2529.pdf) |
| 03 | Security Model Setup | [PDF · 9 pages](Security%20Model%20Setup/BuzzBoard_Deliverable_03_Security_Model_Setup%20%281%29.pdf/BuzzBoard_Deliverable_03_Security_Model_Setup%2520%25281%2529.pdf) |
| 04 | Lightning App & LWC | [PDF · 10 pages](Lightning%20App%20%26%20LWC/BuzzBoard_Deliverable_04_Lightning_App_and_LWC.pdf/BuzzBoard_Deliverable_04_Lightning_App_and_LWC.pdf) |
| 05 | Reports & Dashboards | [PDF · 9 pages](Reports%20%26%20Dashboards/BuzzBoard_Deliverable_05_Reports_and_Dashboards.pdf/BuzzBoard_Deliverable_05_Reports_and_Dashboards.pdf) |
| 06 | Final Demo Video | [MP4](Final%20Demo%20Video/demo_video.mp4/demo_video.mp4) |

## How to review the project

1. Start with the object configuration and automation reports.
2. Review the security model and Lightning application evidence.
3. Review the reports and dashboard examples.
4. Open or download the final demo video.

The current repository is a **documentation and demonstration archive** synchronized from SkillWallet. It does not yet contain a standalone Salesforce DX project, complete Apex/LWC source files or deployable metadata. A configured Salesforce org and appropriate user access are needed to run the actual application.

## Known limitations and future scope

- External social media publishing and engagement collection are manual; API integration is a future enhancement.
- Native Salesforce Path and dependent picklists were not configured.
- Approval email alerts are configured, but successful external email delivery was not verified; in-app notifications provide a working alternative for the demonstrated reminders.
- Additional source and metadata exports, broader automated tests, approval escalation and failure monitoring would improve deployment readiness and reliability.

## Project credits

Developed as a six-member SkillWallet group project in Salesforce Developer Edition. The linked deliverables document the team's implementation, testing and known limitations.
