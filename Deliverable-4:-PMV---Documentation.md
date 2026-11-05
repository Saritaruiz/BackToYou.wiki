# Deliverable 4: PMV + Documentation

## 1. Validation of Product Vision and Course Requirements

### 1.1. Product Vision Board Validation

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| **Vision** | At the beginning of the project, we envisioned a web application that would simplify the process of searching for and recovering lost items at the university. The goal was to centralize a previously scattered process into a single digital platform for students and employees. | Partially Achieved | The main purpose of the BackToYou platform is to centralize the publication, search, and management of lost and found items within the university community. |
| **Target Group** | Our target users were students and employees of Universidad EAFIT who have valid institutional credentials, particularly an `@eafit.edu.co` email address. | Fully Achieved | Registration is restricted to users with a valid institutional EAFIT email address, preventing users with external email domains from creating an account. |
| **Needs** | The main need identified was the decentralization of the lost-and-found process at the university, where information about lost or found objects could be scattered across different channels and difficult for users to access. | Fully Achieved | BackToYou allows users to publish lost and found items with their corresponding information in a centralized platform, making those reports visible and searchable by other users. |
| **Product** | BackToYou was initially conceived as a centralized web platform where members of the EAFIT community could report lost and found items, browse available reports, search for specific objects, and communicate through an organized and secure process. | Fully Achieved | The final MVP includes user registration and authentication, lost and found item reporting, image uploads, report browsing and advanced filtering, report details, moderation, internal communication with replies, match suggestions, in-app notifications, report expiration and renewal, report management, AI-assisted descriptions, and administrative functionalities. |
| **Business Goals** | The project aimed to provide EAFIT with a more organized, accessible, and efficient digital alternative for managing lost and found items, increasing the possibility of reconnecting objects with their owners while reducing dependence on informal and disconnected communication channels. | Partially Achieved | The MVP successfully implements the main workflows required to centralize the lost-and-found process. However, its impact at the university-wide level has not yet been measured through long-term use or adoption by a large number of real users. |

---

### 1.2. Data Analytics Requirement Validation

BackToYou incorporates data analytics through the **Lost Item Statistics Dashboard**, which provides administrators with information about lost-item reports and their recovery behavior.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| **Lost Item Statistics Dashboard** | Lost item reports and their current status | Provides the total number of lost reports and their distribution among Active, Expired, Recovered, Pending Review, and Rejected reports. | Helps administrators understand the current state and volume of lost-item reports in the platform. |
| **Recovery Rate** | Active, Expired, and Recovered lost-item reports | Shows the percentage of approved lost items that have been marked as recovered. | Helps evaluate how effectively the platform is contributing to the recovery of reported objects. |
| **Category Distribution** | Lost reports and their associated categories | Identifies which categories contain the highest number of lost-item reports. | Helps administrators identify the types of objects that are lost most frequently and recognize recurring patterns. |
| **Monthly Report Trends** | Creation dates of lost-item reports from the last 12 months | Shows how the number of lost-item reports changes over time. | Helps administrators identify periods with higher lost-item activity and analyze trends in the use of the platform. |

---

### 1.3. Project Requirements

A total of **45 requirements** were defined throughout the project. At the time of Deliverable 4, **44 requirements have been completed and 1 is in progress**. Some were delivered with a different scope from the first plan; the [requirements page](https://github.com/Saritaruiz/BackToYou/wiki/requirements#changes-from-the-first-plan) lists those changes.

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| FR01 | User Registration | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR02 | User Login | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR03 | Create Lost Item Report | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR04 | Create Found Item Report | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR05 | Upload Item Image | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR06 | Browse Reports | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR07 | Search Items | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR08 | Contact Reporter | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR09 | Access Administration Panel | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR10 | Moderate Reports | Yes | Sprint 1 | Isabel Acevedo Acosta |
| FR11 | Edit Report | Yes | Sprint 2 | Sara Ruiz |
| FR12 | Delete Report | Yes | Sprint 2 | Sara Ruiz |
| FR13 | Mark Item as Recovered | Yes | Sprint 2 | Sara Ruiz |
| FR14 | Manage Categories | Yes | Sprint 2 | Isabel Acevedo Acosta |
| FR15 | Email Notifications | Yes | Sprint 2 | Isabel Acevedo Acosta |
| FR16 | Report History | Yes | Sprint 2 | Sara Ruiz |
| FR17 | Report Submission Confirmation | Yes | Sprint 2 | Isabel Acevedo Acosta |
| FR18 | View Report Details | Yes | Sprint 2 | Sara Ruiz |
| FR19 | Manage User Accounts | Yes | Sprint 3 | Sara Ruiz |
| FR20 | Manage Administrator Accounts | Yes | Sprint 3 | Sara Ruiz |
| FR21 | Edit and Remove Pending Reports | Yes | Sprint 3 | Sara Ruiz |
| FR22 | AI-Based Object Description | Yes | Sprint 3 | Sara Ruiz |
| FR23 | Description Method Selection | Yes | Sprint 3 | Isabel Acevedo Acosta |
| FR24 | Recent Reports Feed | Yes | Sprint 3 | Isabel Acevedo Acosta |
| FR25 | Lost Item Statistics Dashboard | Yes | Sprint 3 | Isabel Acevedo Acosta |
| FR26 | In-App Report Review Notification | Yes | Sprint 4 | Isabel Acevedo Acosta |
| NFR27 | Layout and Page Centering | Yes | Sprint 3 | Sara Ruiz |
| NFR28 | Brand Color Palette | Yes | Sprint 3 | Sara Ruiz |
| NFR29 | Typography | Yes | Sprint 4 | Isabel Acevedo Acosta |
| NFR30 | Brand Logo | Yes | Sprint 4 | Isabel Acevedo Acosta |
| NFR31 | Consistent User Experience | Yes | Sprint 4 | Sara Ruiz |
| NFR32 | UI Components and Interaction States | Yes | Sprint 4 | Sara Ruiz |
| NFR33 | Application Performance | Yes | Sprint 4 | Isabel Acevedo Acosta |
| NFR34 | Security and Privacy | Yes | Sprint 3 | Sara Ruiz |
| NFR35 | Automated Testing | In Progress | Sprints 1–3 | Sara Ruiz · Isabel Acevedo Acosta |
| NFR36 | Motion and Animations | Yes | Sprint 4 | Sara Ruiz |
| NFR37 | Category Iconography | Yes | Sprint 4 | Sara Ruiz |
| NFR38 | Editorial Page Design | Yes | Sprint 4 | Sara Ruiz |
| FR39 | Password Recovery and Change | Yes | Sprint 4 | Sara Ruiz |
| FR40 | Reply to Contact Messages | Yes | Sprint 4 | Isabel Acevedo Acosta |
| FR41 | Lost and Found Match Suggestions | Yes | Sprint 4 | Isabel Acevedo Acosta |
| FR42 | Advanced Search Filters and Sorting | Yes | Sprint 4 | Isabel Acevedo Acosta |
| FR43 | Flag Inappropriate Reports | Yes | Sprint 4 | Sara Ruiz |
| FR44 | Moderation Activity Log | Yes | Sprint 4 | Sara Ruiz |
| FR45 | Report Expiration and Renewal | Yes | Sprint 4 | Isabel Acevedo Acosta |

#### Requirement Status Summary

- **Completed:** 44 of 45
- **In Progress:** 1 of 45 (NFR35: 584 of the 586 tests pass, and FR42 does not have tests of its own yet)
- **Pending:** 0 of 45

---

### 1.4. Deployment Validation

**Deployment Platform:**  
Amazon Web Services (AWS), Amazon EC2 inside an AWS Academy Learner Lab

**Deployment URL:**  
[http://54.205.59.211](http://54.205.59.211)

**Deployment Evidence:**  

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/65327ef9-f0b0-41e5-8a9d-caede7348962" />

**Deployment Architecture:**  

| Element | Configuration |
|---|---|
| **Server** | Amazon EC2 `t3.micro` instance (Ubuntu Server 24.04 LTS), region `us-east-1` |
| **Public address** | Elastic IP `54.205.59.211`, which stays the same when the instance is restarted |
| **Web server** | Nginx receives the requests, serves static files and uploaded images, and forwards the rest to the application |
| **Application server** | Gunicorn runs the Django application as a `systemd` service that starts automatically with the server |
| **Database** | SQLite, stored on the instance's disk |
| **Uploaded images** | Stored on the instance's disk (`media_local/`) |
| **Configuration** | Secret key, `DEBUG=False`, allowed hosts, the email account, and the Gemini key are read from environment variables in `/etc/backtoyou.env`, outside the repository |
| **Network access** | Security group allows HTTP (80) and HTTPS (443) from anywhere, and SSH (22) only from the team's IP address |

The deployment scripts and configuration files are included in the repository in the [`deploy/`](https://github.com/Saritaruiz/BackToYou/tree/main/deploy) folder (`setup.sh`, `nginx.conf` and `backtoyou.service`), so the deployment can be reproduced on a new server.

**Deployment Limitations:**  

The current AWS deployment was created primarily for academic demonstration and MVP validation purposes. Although the application can be accessed and tested by end users, the deployment has the following limitations:

- **Availability:** the AWS Academy Learner Lab stops the instance when each lab session ends, so the application is only reachable while a session is active.
- **No HTTPS:** the application is served over HTTP through a public IP address, without a domain name or TLS certificate.
- **AI-based description (FR22) needs a key:** the `gemma3:4b` vision model requires about 5 GB of RAM, more than the instance provides, so the server uses the Google Gemini API when `GEMINI_API_KEY` is set in `/etc/backtoyou.env`. Without a key, the rest of the application works normally and the AI button is shown as unavailable.
- **Email needs an account:** password recovery (FR39) and email notifications (FR15) are sent only when an email account is set in `/etc/backtoyou.env`. Without it, they are only written to the service log.
- **Latest changes:** the changes that are only in the `Sara` branch reach the server after they are merged into `main` and deployed with `deploy/setup.sh`.
- **Single server:** there is no load balancing, automatic scaling, monitoring or automated backups.

Additional infrastructure, monitoring, scalability mechanisms, security hardening, and backup strategies would be required before deploying BackToYou as a university-wide production service.

---
## 2. System Design

### 2.1. Deployment View

The following deployment diagram represents the final deployment architecture of BackToYou on Amazon Web Services (AWS).

```mermaid
flowchart TB

    Mobile["«Device»<br/>Client Mobile<br/><br/>«Execution Environment»<br/>Mobile Web Browser<br/>Android / iOS"]

    PC["«Device»<br/>Client PC / Laptop<br/><br/>«Execution Environment»<br/>Web Browser<br/>Windows / macOS"]

    Fonts["«External Service»<br/>Google Fonts"]

    Gmail["«External Service»<br/>Gmail SMTP<br/>smtp.gmail.com"]

    Gemini["«External Service»<br/>Google Gemini API<br/><br/>FR22 AI Description<br/>Used when GEMINI_API_KEY is set"]

    Ollama["«Optional Local Service»<br/>Ollama<br/>gemma3:4b<br/><br/>FR22 AI Description<br/>Local environment only<br/>Not used on the EC2 instance"]

    subgraph AWS["«Cloud Environment» Amazon Web Services"]

        subgraph EC2["«Device» AWS EC2 Instance<br/>Ubuntu 24.04"]

            Nginx["«Execution Environment»<br/>Nginx"]

            Gunicorn["«Execution Environment»<br/>Gunicorn 26.2.0<br/>Python + Django 6.0.7"]

            App["«Artifact»<br/>BackToYou Django Application<br/><br/>backtoyou/<br/>accounts/<br/>reports/<br/>templates/<br/>requirements.txt"]

            DB[("«Database»<br/>SQLite<br/>local.sqlite3<br/><br/>User<br/>Category<br/>ItemReport<br/>ContactMessage<br/>ReportFlag<br/>ModerationLogEntry<br/>ReportReviewNotification<br/>LoginFailure")]

            Media["«Artifact»<br/>Media Storage<br/>media_local/reports/<br/><br/>Uploaded report images"]

            Static["«Artifact»<br/>Static Files<br/>staticfiles/<br/><br/>CSS<br/>JavaScript<br/>Images<br/>Brand assets"]

            Console["Console Email Backend<br/>Fallback when SMTP is not configured"]

        end
    end

    Mobile -->|HTTP / HTTPS| Nginx
    PC -->|HTTP / HTTPS| Nginx

    Mobile -.->|HTTPS| Fonts
    PC -.->|HTTPS| Fonts

    Nginx -->|Reverse Proxy| Gunicorn
    Gunicorn -->|WSGI| App

    App -->|Reads / Writes| DB
    App -->|Stores Images| Media

    Nginx -->|Serves /media/| Media
    Nginx -->|Serves /static/| Static

    App -->|SMTP / TLS| Gmail
    App -.->|Fallback| Console

    App -.->|HTTPS - FR22| Gemini
    App -.->|Local HTTP API - FR22| Ollama
```

The deployment diagram shows how BackToYou is deployed on an **AWS EC2 instance running Ubuntu 24.04**. Client devices access the application through web browsers using HTTP/HTTPS requests.

**Nginx** acts as the entry point for incoming requests. It serves static and uploaded media files directly and forwards application requests to **Gunicorn**, which acts as the WSGI application server for the **Django 6.0.7** application.

BackToYou uses a local **SQLite database (`local.sqlite3`)** for persistent application data and stores uploaded report images in **`media_local/reports/`**.

The application can use **Gmail SMTP** for email notifications and password recovery when SMTP credentials are configured. Otherwise, Django falls back to the console email backend.

The **FR22 AI-Based Object Description** functionality uses the **Google Gemini API** when `GEMINI_API_KEY` has a value, and otherwise **Ollama with the `gemma3:4b` model**. The small AWS EC2 instance cannot run the vision model, so on the server the functionality depends on the Gemini key; without one, the AI button is disabled.

Web browsers also access **Google Fonts** through HTTPS to load the typography used by the BackToYou interface.

---
---

### 2.2. Implementation View

The implementation view represents the main software components of BackToYou and the dependency relationships between them.

BackToYou is organized primarily around two Django application components:

- **accounts:** responsible for user registration, authentication, password recovery and change, account management, administrator management, roles, account status, and access control.
- **reports:** responsible for Lost and Found reports, report creation and management, moderation, categories, contact messages, statistics, report flagging, moderation activity tracking, AI-assisted descriptions, advanced search, matching suggestions, report renewal, and in-app notifications.

The `reports` component depends on the `accounts` component for authenticated-user information and administrator authorization.

The AI-assisted object description functionality implemented in **FR22** communicates with the **Google Gemini API** when a key is configured, and otherwise with **Ollama** through a local HTTP API, which runs the `gemma3:4b` vision model. The service returns a suggested title, description, and category that the user can review before submitting a report.

The application also uses Django's email functionality for notifications and password recovery. When SMTP credentials are configured, emails can be sent through Gmail SMTP; otherwise, the console email backend is used as a fallback.

```mermaid
flowchart LR

    subgraph ACC["«Component» accounts"]

        subgraph ACC_PUBLIC["Public Interfaces"]
            Register["FR01<br/>register"]
            Login["FR02<br/>login"]
            Logout["FR02<br/>logout"]
            PasswordReset["FR39<br/>password recovery"]
            PasswordChange["FR39<br/>password change"]
        end

        subgraph ACC_ADMIN["Administrator Interfaces"]
            AdminPanel["FR09<br/>administration panel"]
            ManageUsers["FR19<br/>manage users"]
            ManageAdmins["FR20<br/>manage administrators"]
            AdminRequired["administratorRequired"]
        end

        subgraph ACC_INTERNAL["Internal Services"]
            Roles["roles.py"]
            UserModel["User model"]
            AccountMiddleware["active account middleware"]
            LoginFailureModel["LoginFailure model<br/>NFR34"]
        end
    end

    subgraph REP["«Component» reports"]

        subgraph REP_PUBLIC["Public Interfaces"]
            Browse["FR06<br/>browse reports"]
            Search["FR07<br/>search reports"]
            Details["FR18<br/>report details"]
            Recent["FR24<br/>recent reports feed"]
            AdvancedSearch["FR42<br/>advanced search filters<br/>and sorting"]
        end

        subgraph REP_AUTH["Authenticated Interfaces"]
            CreateLost["FR03<br/>create lost report"]
            CreateFound["FR04<br/>create found report"]
            Upload["FR05<br/>upload image"]
            Contact["FR08<br/>contact reporter"]
            ReplyContact["FR40<br/>reply to contact messages"]
            Edit["FR11<br/>edit report"]
            Delete["FR12<br/>delete report"]
            Recovered["FR13<br/>mark recovered"]
            History["FR16<br/>my reports"]
            Confirmation["FR17<br/>submission confirmation"]
            ReviewNotification["FR26<br/>report review notification"]
            AIMethod["FR23<br/>description method"]
            AI["FR22<br/>AI description"]
            MatchSuggestions["FR41<br/>lost and found<br/>match suggestions"]
            Expiration["FR45<br/>report expiration<br/>and renewal"]
            Flag["FR43<br/>flag report"]
        end

        subgraph REP_ADMIN["Administrator Interfaces"]
            Moderate["FR10<br/>moderate reports"]
            Categories["FR14<br/>manage categories"]
            PendingEdit["FR21<br/>edit / remove pending reports"]
            Statistics["FR25<br/>lost statistics"]
            FlaggedReports["FR43<br/>review flagged reports"]
            ActivityLog["FR44<br/>moderation activity log"]
        end

        subgraph REP_INTERNAL["Internal Services"]
            AIService["ai_description.py"]
            EmailService["email_notifications.py<br/>FR15"]
            StatisticsService["statistics.py"]
            QueryService["querysets.py"]
            MatchingService["search.py<br/>FR07, FR41"]
            NotificationService["ReportReviewNotification model<br/>FR26"]
            ExpirationService["ItemReport.expires_at<br/>and querysets.py<br/>FR45"]
            ModerationLogService["moderation_log.py<br/>FR44"]
        end
    end

    Gemini["«External Service»<br/>Google Gemini API"]

    Ollama["«Optional Local Service»<br/>Ollama<br/>gemma3:4b"]

    Email["«Email Service»<br/>Gmail SMTP / Console Backend"]

    REP -->|user authentication<br/>and authorization| ACC

    Moderate --> AdminRequired
    Categories --> AdminRequired
    PendingEdit --> AdminRequired
    Statistics --> AdminRequired
    FlaggedReports --> AdminRequired
    ActivityLog --> AdminRequired

    AI --> AIService
    AIMethod --> AIService
    AIService -.->|HTTPS| Gemini
    AIService -.->|Local HTTP API| Ollama

    Contact --> EmailService
    Moderate --> EmailService
    FlaggedReports --> EmailService
    PasswordReset --> Email
    EmailService -.-> Email

    Statistics --> StatisticsService
    Recent --> QueryService
    AdvancedSearch --> QueryService

    Search --> MatchingService
    MatchSuggestions --> MatchingService
    Moderate --> NotificationService
    ReviewNotification --> NotificationService
    Expiration --> ExpirationService
    Moderate --> ModerationLogService
    FlaggedReports --> ModerationLogService
    Login --> LoginFailureModel
```

The component diagram shows the separation of responsibilities between the two main Django applications. The `accounts` component manages identity, authentication, roles, account administration, and password management, while the `reports` component manages the core Lost and Found functionality, moderation, statistics, communication, advanced search, matching, notifications, report lifecycle, report flagging, and AI-assisted descriptions.

Administrative report functionality depends on the authorization mechanisms provided by `accounts`, while FR22 uses the internal `ai_description.py` service to communicate with Google Gemini or Ollama. Email-related functionality is supported through Django's email backend and can use Gmail SMTP when configured.



---

### 2.3. Data Model

The BackToYou data model represents the entities required to manage users, lost and found reports, categories, communication between users, community flags, the moderation history, review notifications, and failed login attempts.

The main entities are:

- **User:** represents registered EAFIT users and administrators. The `role` field distinguishes regular users from BackToYou administrators, and the account also records who last changed its role or status, and when.
- **Category:** represents the classification assigned to lost and found objects, such as Electronics, Keys or Clothing.
- **ItemReport:** represents lost and found item reports created by users. Every new report starts as `PENDING_REVIEW` and can become `ACTIVE`, `REJECTED` or `RECOVERED`; a rejected report returns to `PENDING_REVIEW` when its creator edits it. It stores who moderated it, the rejection reason, its expiration date, when it was recovered, and an optional image. *Expired* is not a stored status: an `ACTIVE` report whose expiration date has passed is shown as expired (FR45).
- **ContactMessage:** represents messages sent by users to the creator of a specific report. A reply from the creator points to the message it answers through `parent_message` (FR40).
- **ReportFlag:** represents a notice sent by a community member about a published report that may be inappropriate (FR43). Each user can flag the same report only once.
- **ModerationLogEntry:** represents a permanent record of each moderation action taken by an administrator (FR44). It keeps a copy of the administrator's email and the report title, so the entry remains readable even if the report is deleted.
- **ReportReviewNotification:** represents the private notice a report creator receives for each moderation decision (FR26). It keeps a copy of the message, so it remains readable even if the report is edited or deleted.
- **LoginFailure:** represents a failed login attempt with the email address that was written. After 5 attempts the login is blocked for 15 minutes, and older attempts are deleted (NFR34).

The relationships between these entities allow users to create reports, associate them with categories, manage report status, communicate about lost or found objects, flag inappropriate content, keep a traceable moderation history, and notify creators of each decision:

- Deleting a user also deletes their reports, messages, flags and notifications.
- A category that is used by reports cannot be deleted.
- References to the administrator who moderated a report, reviewed a flag or performed a logged action are optional. They are cleared if that account is deleted, so the history is preserved.

Django's built-in tables (sessions, permissions, groups and the admin log) are not shown.

```mermaid
erDiagram
    USER ||--o{ ITEM_REPORT : "creates"
    USER ||--o{ ITEM_REPORT : "moderates"
    USER ||--o{ CONTACT_MESSAGE : "sends"
    USER ||--o{ USER : "changes role of"
    USER ||--o{ USER : "changes status of"
    CATEGORY ||--o{ ITEM_REPORT : "classifies"
    ITEM_REPORT ||--o{ CONTACT_MESSAGE : "receives"
    ITEM_REPORT ||--o{ REPORT_FLAG : "receives"
    USER ||--o{ REPORT_FLAG : "flags"
    USER ||--o{ REPORT_FLAG : "reviews"
    USER ||--o{ MODERATION_LOG_ENTRY : "performs"
    ITEM_REPORT ||--o{ MODERATION_LOG_ENTRY : "is recorded in"
    CONTACT_MESSAGE ||--o{ CONTACT_MESSAGE : "is answered by"
    USER ||--o{ REPORT_REVIEW_NOTIFICATION : "receives"
    ITEM_REPORT ||--o{ REPORT_REVIEW_NOTIFICATION : "is about"
    MODERATION_LOG_ENTRY ||--o| REPORT_REVIEW_NOTIFICATION : "produces"

    USER {
        bigint id PK
        varchar(150) username UK "institutional email"
        varchar(254) email UK "unique, case-insensitive"
        varchar(150) first_name "full name"
        varchar(128) password "hashed"
        varchar(20) role "REGULAR_USER | ADMINISTRATOR"
        boolean is_active
        datetime date_joined
        bigint role_changed_by_id FK "nullable, SET_NULL"
        datetime role_changed_at "nullable"
        bigint status_changed_by_id FK "nullable, SET_NULL"
        datetime status_changed_at "nullable"
    }

    CATEGORY {
        bigint id PK
        varchar(100) name UK
    }

    ITEM_REPORT {
        bigint id PK
        varchar(150) title
        text description
        varchar(10) report_type "LOST | FOUND"
        varchar(20) status "PENDING_REVIEW | ACTIVE | RECOVERED | REJECTED"
        date event_date
        varchar(200) location
        varchar(100) image "nullable"
        bigint category_id FK "PROTECT"
        bigint creator_id FK "CASCADE"
        bigint moderated_by_id FK "nullable, SET_NULL"
        datetime moderated_at "nullable"
        datetime recovered_at "nullable"
        varchar(255) rejection_reason "optional"
        datetime expires_at
        datetime created_at
        datetime updated_at
    }

    CONTACT_MESSAGE {
        bigint id PK
        bigint report_id FK "CASCADE"
        bigint sender_id FK "CASCADE"
        bigint parent_message_id FK "nullable, CASCADE"
        text message
        datetime created_at
    }

    REPORT_FLAG {
        bigint id PK
        bigint report_id FK "CASCADE, unique with flagged_by_id"
        bigint flagged_by_id FK "CASCADE"
        varchar(20) reason "FALSE_INFORMATION | OFFENSIVE | PERSONAL_DATA | OTHER"
        text details "optional"
        bigint reviewed_by_id FK "nullable, SET_NULL"
        datetime reviewed_at "nullable"
        datetime created_at
    }

    MODERATION_LOG_ENTRY {
        bigint id PK
        varchar(30) action "APPROVED | REJECTED | EDITED | REMOVED | FLAGS_DISMISSED | REMOVED_FROM_PUBLIC"
        bigint administrator_id FK "nullable, SET_NULL"
        varchar(254) administrator_email "copy at action time"
        bigint report_id FK "nullable, SET_NULL"
        varchar(150) report_title "copy at action time"
        varchar(255) details "optional"
        datetime created_at
    }

    REPORT_REVIEW_NOTIFICATION {
        bigint id PK
        bigint recipient_id FK "CASCADE"
        bigint report_id FK "nullable, SET_NULL"
        bigint moderation_entry_id FK "unique, CASCADE"
        varchar(10) kind "APPROVED | REJECTED"
        text message "copy at decision time"
        datetime created_at
        datetime read_at "nullable"
    }

    LOGIN_FAILURE {
        bigint id PK
        varchar(254) email
        datetime created_at
    }
```

---

---

## 3. Usability Analysis

To evaluate the usability of BackToYou, an MVP validation activity was conducted with students from Universidad EAFIT, representing potential users of the platform.

During the validation, participants were shown the main workflows and functionalities of the web application, including browsing lost and found reports, creating reports, searching for items, viewing report information, and interacting with the platform's main interface.

Participants were asked for feedback regarding ease of navigation, clarity of the reporting process, usefulness of the main functionalities, visual design, usefulness within the EAFIT community, and possible improvements.

Overall, the feedback was positive. Participants described the application as easy to understand, intuitive, visually simple and functional, and useful for centralizing the lost-and-found process within the university. They also highlighted the usefulness of organizing reports by categories and location and considered BackToYou a tool they would personally use.

### Usability Findings

| Usability Issue | Severity (High / Medium / Low) | Improvement Implemented |
|---|---|---|
| The current search experience could be improved with more specific filters by university location, helping users narrow down reports more efficiently. | Medium | FR42 added filters by location and date range and a choice of order to the report list. The location filter is free text; a list of specific university locations is proposed as a future improvement. |
| The application does not currently notify users when a newly published item is similar to an item they previously reported as lost. | Medium | FR41 shows possible matches to the creator of a report when they open it. A future improvement would be to notify them automatically when a similar report is published. |
| Although the current interface was considered easy to use, continued testing with more users is needed to identify additional usability improvements that may only appear during real-world use. | Low | The current interface was maintained based on positive user feedback, and additional usability testing is proposed for future iterations after broader deployment. |

### User Feedback Summary

Participants highlighted the following positive aspects:

- The application is easy to understand and intuitive to use.
- Reporting lost or found items appears to be a quick and simple process.
- Having all lost and found reports in one place makes the recovery process easier.
- Categories and locations help users find relevant reports more efficiently.
- The visual design was described as simple, sober, and functional.
- The name **BackToYou** was considered creative, memorable, and aligned with the purpose of the application.
- Participants indicated that they would personally use the application if they lost or found an item at the university.

### Suggested Future Improvements

Based on the feedback received, the main suggested improvements were:

- Add notifications when a new report is similar to an item previously reported as lost.
- Improve filtering by specific university locations.
- Continue evaluating the application with real users after deployment to identify additional usability needs through actual use.

### Validation Evidence

<img width="1266" height="1045" alt="Captura de pantalla 2026-10-28 214353" src="https://github.com/user-attachments/assets/051a62d9-4f5d-4c85-afa5-2b36f9b90db3" />
<img width="1267" height="1057" alt="Captura de pantalla 2026-10-28 214439" src="https://github.com/user-attachments/assets/d01b9a9a-ddac-4f75-928e-0f6813845207" />

---

## 4. Repository

The source code of BackToYou is hosted in a public GitHub repository. The repository contains the complete source code of the application, its requirements, documentation, issues associated with the project requirements, and the commit history of both team members.

**GitHub Repository:**  
[https://github.com/Saritaruiz/BackToYou](https://github.com/Saritaruiz/BackToYou)

**Main Branch:** `main`

**Development Branch:** `Sara`, which holds the latest Sprint 4 changes until they are merged into `main`.

### Team Members

- Sara Ruiz
- Isabel Acevedo Acosta

Both team members contributed to the repository throughout the different development sprints. Commits were used to document the implementation of functional and non-functional requirements, fixes, visual improvements, testing, and other changes made during the development of BackToYou.

The project requirements are also tracked through GitHub Issues, allowing each requirement to be associated with its implementation and responsible team member.

### Main Libraries and Dependencies

The application currently uses the following Python dependencies:

| Library | Version | Purpose |
|---|---|---|
| Django | 6.0.7 | Main web framework used to implement the application. |
| Pillow | 12.2.0 | Image processing and management for report images. |
| python-dotenv | 1.2.3 | Management of environment variables and configuration files. |
| gunicorn | 26.2.0 | Application server used in the AWS deployment. |

The AI-assisted object description functionality uses the **Google Gemini API** when a key is configured, and otherwise **Ollama** with the `gemma3:4b` vision model. Both are external services and are therefore not installed through `requirements.txt`.

### Local Installation

```bash
git clone https://github.com/Saritaruiz/BackToYou.git
cd BackToYou
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_categories
python manage.py runserver
```

The [README](https://github.com/Saritaruiz/BackToYou/blob/Sara/README.md) explains the setup of the AI description, email, translations, tests, and deployment.

---

## 5. Executive Project Infographic

The following infographic summarizes the most important aspects of BackToYou, including the problem addressed, the proposed solution, the main implemented features, the technology stack, and the final project results.

<img width="800" height="2000" alt="Infografía consejos de emprendimiento simple azul" src="https://github.com/user-attachments/assets/05d76a04-de23-4945-9c26-3c4a4bca0d1c" />

[See the infographic in Canva](https://canva.link/hxex6kfpcfvon22)

### Project Overview

- **Project Name:** BackToYou
- **Slogan:** *Lost. Found. Back to You.*
- **Team Members:** Sara Ruiz and Isabel Acevedo Acosta
- **Institution:** Universidad EAFIT
- **Course:** Proyecto Integrador 1

### Problem Statement

The lost-and-found process at Universidad EAFIT is decentralized, making it difficult for students and employees to know where to report, search for, or recover lost objects. Information can be distributed across different channels, reducing the chances of successfully reconnecting lost items with their owners.

### Proposed Solution

BackToYou is a centralized web application for the EAFIT community that allows users to report lost and found objects, upload images, browse and search reports, contact other users, and track the recovery process. The platform also provides moderation tools for administrators, AI-assisted object descriptions, statistics, and other features that make the lost-and-found process more organized, accessible, and efficient.

### System Snapshot

[Insert screenshot showing the main BackToYou interface or one of the most representative workflows.]

### Main Implemented Features

- Institutional user registration and authentication.
- Creation of Lost and Found reports.
- Image uploads for reported objects.
- Search and browsing of reports.
- Report details and report history.
- Internal contact between users.
- Report editing and deletion.
- Marking items as recovered.
- Administrative report moderation.
- Category management.
- User and administrator account management.
- AI-assisted object descriptions.
- Recent reports feed.
- Lost item statistics dashboard.
- Password recovery and password change.
- Report flagging and moderation activity tracking.
- Advanced search filters and sorting.
- Replies to contact messages.
- Lost and found match suggestions.
- In-app report review notifications.
- Report expiration and renewal.
- Interface in Spanish and English.
- Responsive and consistent user interface.

### Technology Stack

- **Backend:** Django 6.0.7
- **Language:** Python
- **Database:** SQLite
- **Frontend:** Django Templates, HTML and CSS
- **Image Management:** Pillow
- **Configuration:** python-dotenv
- **AI Integration:** Google Gemini API, or Ollama with `gemma3:4b`
- **Deployment:** Amazon Web Services (AWS) EC2, with Nginx and Gunicorn
- **Version Control:** Git and GitHub

### Project Links

**Source Code Repository:**  
https://github.com/Saritaruiz/BackToYou

**Deployed Application:**  
[http://54.205.59.211](http://54.205.59.211) (available while the AWS Academy lab session is active)

---

## 6. Limitations and Future Work

The current version of BackToYou successfully implements the main workflows required for a centralized lost-and-found platform at Universidad EAFIT. However, as an MVP, the system still has technical and functional limitations that could be addressed in future versions.

### Technical Limitations

- The current deployment was designed mainly for academic demonstration and MVP validation rather than large-scale production use.
- The application does not currently include advanced scalability, high-availability, or load-balancing mechanisms.
- The current database solution is appropriate for the project scope, but a more robust database system would be preferable for a production environment with a larger number of users and reports.
- The AI-assisted description functionality depends on an external service: the Google Gemini API with a valid key, or Ollama with the configured vision model.
- Report lists are not paginated, uploaded images are stored at their original size, and static files have no explicit browser-cache headers (NFR33).
- Additional production-level monitoring, backup strategies, and security hardening would be required before using the platform at a university-wide scale.

### Functional Limitations

- The location filter is free text, and an end date earlier than the start date shows no results instead of an error (FR42).
- Possible matches appear only when the creator opens their report; users do not receive automatic notifications about them (FR41).
- Only the report creator can reply. Senders are not notified of replies by email and cannot open the messages once the report stops being public (FR40).
- Reports expire 30 days after approval or renewal without a reminder (FR45).
- The texts added for FR26, FR40, FR41, FR42, and FR45 have no Spanish translation yet.
- The effectiveness of the platform has not yet been evaluated through long-term use by a large number of real users from the university community.

### Planned but Not Completed Features

FR26, FR40, FR41, FR42, FR45, and NFR33, which were pending when this deliverable was first written, were completed and closed in the backlog on November 5, 2026. NFR35 remains in progress (section 1.3). The following parts of the first plan were not built:

- **FR26 — In-App Report Review Notification:** a count of unread notifications in the menu, and in-app notifications for reports removed after flags.
- **FR40 — Reply to Contact Messages:** replies from the sender, email notifications for replies, and read-only conversations on Recovered reports.
- **FR41 — Lost and Found Match Suggestions:** an email to the creators of matching Lost reports when a Found report is approved.
- **FR42 — Advanced Search Filters and Sorting:** a specific error for reversed dates, and keeping the filters between pages.
- **FR45 — Report Expiration and Renewal:** the reminder email, the 7-day grace period, and the daily process.
- **NFR33 — Application Performance:** pagination of the report lists, reduced images, browser-cache headers, and measured response-time targets.

### Future Enhancements

Future versions of BackToYou could include the following improvements:

- Send notifications when the system identifies a possible match for a report.
- Expand the internal messaging system to support replies from both participants and email notifications for each reply.
- Offer the specific university locations as a list in the search filters.
- Send a reminder before a report expires.
- Improve application performance and scalability for a larger number of simultaneous users, including pagination of the report lists and reduced images.
- Migrate to infrastructure and database services designed for production-scale use if the application is adopted by the university.
- Conduct broader usability testing with students and employees after deployment to identify additional improvements based on real-world usage.
- Introduce additional analytics to identify patterns in lost items, recovery rates, locations, and categories over longer periods of time.

---

## 7. Project Management

### 7.1. Backlog

The updated backlog is in the [GitHub Project](https://github.com/users/Saritaruiz/projects/5), with one issue per requirement.

| Information | Where it is |
|---|---|
| Requirement identifier and description | Issue title and body |
| Acceptance criteria | Issue body and [Software Requirements Specification](https://github.com/Saritaruiz/BackToYou/wiki/Deliverable-1:-Project-definition-and-Software-Requirements-Specification) |
| Updated status | Status column of the GitHub Project and [requirements page](https://github.com/Saritaruiz/BackToYou/wiki/requirements) |
| Responsible team member | Issue assignee and table in section 1.3 |

---

### 7.2. Weekly Meetings

[Insert the updated weekly meetings record here.]

Each weekly meeting should include:

- What was done during the previous week
- What will be done during the current week
- Obstacles or blockers
- Product Owner meetings, if applicable
- Follow-up activities with project managers

## Weekly Meetings Matrix

| Week | Meeting Date | Sara Ruiz | Isabel Acevedo | Weekly Objective |
|---|---|---|---|---|
| September 13–19 | September 14 | Fixed and organized the 404 error. | Performed minor code refactoring and cleanup. | Organize the weekly work and continue progress toward Delivery 3. |
| September 20–26 | September 21 | Completed requirements FR20 and FR21. | Work in progress on requirements FR22, FR23, and FR24. | Organize the weekly work and continue progress toward Delivery 3. |
| September 27–October 2 | September 28 | Worked on requirement FR22. | Worked on requirement FR25. | Continue progress toward Delivery 3. New requirements focused on usability and BackToYou's brand identity were defined and will be worked on during the week of October 5–9. |
| October 5–9 | October 7 | Worked on implementing the color palette across the application and refining additional visual details. | Worked on the final details of the functional requirements, as well as the typography system and logo integration. | Finalize the remaining functional and visual aspects of BackToYou and strengthen the application's brand identity. |
| October 11–15 | October 13 | Participated in the development and preparation of the MVP video and the user feedback activity. | Participated in the development and preparation of the MVP video and the user feedback activity. | Prepare the MVP presentation and gather feedback from other EAFIT students about the usability, functionality, and overall perception of the web application. |
| October 19–23 | October 20 | Implemented password recovery through email. | Corrected the remaining requirements based on the received feedback and revisions. | Organize the project documentation and prepare the deployment activities for Week 15. |
| October 26–30 | October 27 | Worked on the deployment of the BackToYou application. | Organized and updated the project documentation for Deliverable 4. | Finalize deployment and consolidate the technical and project documentation for the final delivery. |
| November 2–5 | Planning November 3 | Final verification and completion of the remaining requirements. | Final verification and completion of the remaining requirements. | Complete the final requirements, verify the finished application, and prepare Sprint 4 for the final presentation and review. |

---

### 7.3. Retrospective

#### Continue Doing

- Continue dividing the remaining requirements between team members and tracking their progress through GitHub Issues and commits.
- Continue testing each functionality before integrating it into the final version of the project.
- Continue keeping the Wiki, diagrams, and project documentation aligned with the final state of the application.

#### Start Doing

- Complete and validate the remaining Sprint 4 requirements before the final delivery.
- Perform a final review of application performance, usability, deployment, and documentation before closing the project.

#### Stop Doing

- Stop postponing requirements until the final days of the sprint, since this reduces the time available for testing and integration.
- Stop allowing local branches and the main branch to remain out of sync for long periods of time.
- Stop making functional or visual changes without updating the corresponding documentation.

## External Feedback and Recommendations

As part of the project validation process, a Project Management team reviewed **BackToYou** and provided feedback regarding usability, interface design, implementation feasibility, and possible improvements.

### Positive Feedback

- The overall front-end design was considered visually strong and well executed.
- From a user experience perspective, the platform was perceived as **intuitive, well designed, and easy to use**.
- The reviewers considered the solution **feasible for implementation by the university**, provided that additional security improvements are made.
- The general structure of the product was considered appropriate and understandable for its intended users.

### Recommendations

- **Home page organization:** Consider removing the report listing from the home page and keeping report-related content mainly within the dedicated Reports section.
- **Button typography:** Review the typography used in some buttons to improve visual consistency and readability.
- **Language consistency:** If the university implements the platform, the entire interface should preferably use a single language consistently.
- **Primary action visibility:** The buttons for creating **Lost** and **Found** reports should be more visually prominent, since they represent the main actions and core purpose of the platform.
- **Interactive password requirements:** During account creation, password requirements should provide real-time visual feedback, such as a check mark when a condition is satisfied or an “X” when it is not.
- **Email-related issue:** Correct the identified issue related to email handling.
- **Report creation guidance:** Clearly indicate which fields are mandatory and which are optional when creating a report. This can reduce friction and make the reporting process faster for users.
- **Responsive design:** Improve responsiveness across different screen sizes. The mobile version currently feels visually crowded and should be adapted more carefully for smaller devices.

### Overall Assessment

The feedback suggests that **BackToYou has a solid usability foundation and a well-designed interface**, while the main opportunities for improvement are related to interface prioritization, responsive design, form guidance, consistency, and security hardening.

---

## 8. Sprint Review

**Status:** Doing in class