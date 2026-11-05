# Deliverable 4: PMV + Documentation

## 1. Validation of Product Vision and Course Requirements

### 1.1. Product Vision Board Validation

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| **Vision** | At the beginning of the project, we envisioned a web application that would simplify the process of searching for and recovering lost items at the university. The goal was to centralize a previously scattered process into a single digital platform for students and employees. | Partially Achieved | The main purpose of the BackToYou platform is to centralize the publication, search, and management of lost and found items within the university community. |
| **Target Group** | Our target users were students and employees of Universidad EAFIT who have valid institutional credentials, particularly an `@eafit.edu.co` email address. | Fully Achieved | Registration is restricted to users with a valid institutional EAFIT email address, preventing users with external email domains from creating an account. |
| **Needs** | The main need identified was the decentralization of the lost-and-found process at the university, where information about lost or found objects could be scattered across different channels and difficult for users to access. | Fully Achieved | BackToYou allows users to publish lost and found items with their corresponding information in a centralized platform, making those reports visible and searchable by other users. |
| **Product** | BackToYou was initially conceived as a centralized web platform where members of the EAFIT community could report lost and found items, browse available reports, search for specific objects, and communicate through an organized and secure process. | Fully Achieved | The final MVP includes user registration and authentication, lost and found item reporting, image uploads, report browsing and filtering, report details, moderation, internal communication, report management, AI-assisted descriptions, and administrative functionalities. |
| **Business Goals** | The project aimed to provide EAFIT with a more organized, accessible, and efficient digital alternative for managing lost and found items, increasing the possibility of reconnecting objects with their owners while reducing dependence on informal and disconnected communication channels. | Partially Achieved | The MVP successfully implements the main workflows required to centralize the lost-and-found process. However, its impact at the university-wide level has not yet been measured through long-term use or adoption by a large number of real users. |

---

### 1.2. Data Analytics Requirement Validation

BackToYou incorporates data analytics through the **Lost Item Statistics Dashboard**, which provides administrators with information about lost-item reports and their recovery behavior.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| **Lost Item Statistics Dashboard** | Lost item reports and their current status | Provides the total number of lost reports and their distribution among Active, Recovered, Pending Review, and Rejected reports. | Helps administrators understand the current state and volume of lost-item reports in the platform. |
| **Recovery Rate** | Active and Recovered lost-item reports | Shows the percentage of reported lost items that have been marked as recovered. | Helps evaluate how effectively the platform is contributing to the recovery of reported objects. |
| **Category Distribution** | Lost reports and their associated categories | Identifies which categories contain the highest number of lost-item reports. | Helps administrators identify the types of objects that are lost most frequently and recognize recurring patterns. |
| **Monthly Report Trends** | Creation dates of lost-item reports from the last 12 months | Shows how the number of lost-item reports changes over time. | Helps administrators identify periods with higher lost-item activity and analyze trends in the use of the platform. |

---

### 1.3. Project Requirements

A total of **45 requirements** were defined throughout the project. At the time of Deliverable 4, **39 requirements have been completed, 1 is in progress, and 5 remain pending**.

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
| FR26 | In-App Report Review Notification | No | Sprint 4 | Isabel Acevedo Acosta |
| NFR27 | Layout and Page Centering | Yes | Sprint 3 | Sara Ruiz |
| NFR28 | Brand Color Palette | Yes | Sprint 3 | Sara Ruiz |
| NFR29 | Typography | Yes | Sprint 4 | Isabel Acevedo Acosta |
| NFR30 | Brand Logo | Yes | Sprint 4 | Isabel Acevedo Acosta |
| NFR31 | Consistent User Experience | Yes | Sprint 4 | Sara Ruiz |
| NFR32 | UI Components and Interaction States | Yes | Sprint 4 | Sara Ruiz |
| NFR33 | Application Performance | In Progress | Sprint 4 | Isabel Acevedo Acosta |
| NFR34 | Security and Privacy | Yes | Sprint 3 | Sara Ruiz |
| NFR35 | Automated Testing | Yes | Sprints 1–3 | Sara Ruiz · Isabel Acevedo Acosta |
| NFR36 | Motion and Animations | Yes | Sprint 4 | Sara Ruiz |
| NFR37 | Category Iconography | Yes | Sprint 4 | Sara Ruiz |
| NFR38 | Editorial Page Design | Yes | Sprint 4 | Sara Ruiz |
| FR39 | Password Recovery and Change | Yes | Sprint 4 | Sara Ruiz |
| FR40 | Reply to Contact Messages | No | Sprint 4 | Isabel Acevedo Acosta |
| FR41 | Lost and Found Match Suggestions | No | Sprint 4 | Isabel Acevedo Acosta |
| FR42 | Advanced Search Filters and Sorting | No | Sprint 4 | Isabel Acevedo Acosta |
| FR43 | Flag Inappropriate Reports | Yes | Sprint 4 | Sara Ruiz |
| FR44 | Moderation Activity Log | Yes | Sprint 4 | Sara Ruiz |
| FR45 | Report Expiration and Renewal | No | Sprint 4 | Isabel Acevedo Acosta |

#### Requirement Status Summary

- **Completed:** 39 of 45
- **In Progress:** 1 of 45
- **Pending:** 5 of 45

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
| **Configuration** | Secret key, `DEBUG=False` and allowed hosts are read from environment variables in `/etc/backtoyou.env`, outside the repository |
| **Network access** | Security group allows HTTP (80) and HTTPS (443) from anywhere, and SSH (22) only from the team's IP address |

The deployment scripts and configuration files are included in the repository in the [`deploy/`](https://github.com/Saritaruiz/BackToYou/tree/main/deploy) folder (`setup.sh`, `nginx.conf` and `backtoyou.service`), so the deployment can be reproduced on a new server.

**Deployment Limitations:**  

The current AWS deployment was created primarily for academic demonstration and MVP validation purposes. Although the application can be accessed and tested by end users, the deployment has the following limitations:

- **Availability:** the AWS Academy Learner Lab stops the instance when each lab session ends, so the application is only reachable while a session is active.
- **No HTTPS:** the application is served over HTTP through a public IP address, without a domain name or TLS certificate.
- **AI-based description (FR22) disabled:** the `gemma3:4b` vision model requires about 5 GB of RAM, more than the instance provides. The rest of the application works normally and the AI button is shown as unavailable.
- **Email disabled:** password recovery (FR39) and email notifications (FR15) are not configured on the deployed instance.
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

    Ollama["«Optional Local Service»<br/>Ollama<br/>gemma3:4b<br/><br/>FR22 AI Description<br/>Available in local environment<br/>Disabled on current small EC2 deployment"]

    subgraph AWS["«Cloud Environment» Amazon Web Services"]

        subgraph EC2["«Device» AWS EC2 Instance<br/>Ubuntu 24.04"]

            Nginx["«Execution Environment»<br/>Nginx"]

            Gunicorn["«Execution Environment»<br/>Gunicorn 26.2.0<br/>Python + Django 6.0.7"]

            App["«Artifact»<br/>BackToYou Django Application<br/><br/>backtoyou/<br/>accounts/<br/>reports/<br/>templates/<br/>requirements.txt"]

            DB[("«Database»<br/>SQLite<br/>local.sqlite3<br/><br/>User<br/>Category<br/>ItemReport<br/>ContactMessage<br/>ReportFlag<br/>ModerationLogEntry")]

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

    App -.->|Local HTTP API - FR22| Ollama
```

The deployment diagram shows how BackToYou is deployed on an **AWS EC2 instance running Ubuntu 24.04**. Client devices access the application through web browsers using HTTP/HTTPS requests.

**Nginx** acts as the entry point for incoming requests. It serves static and uploaded media files directly and forwards application requests to **Gunicorn**, which acts as the WSGI application server for the **Django 6.0.7** application.

BackToYou uses a local **SQLite database (`local.sqlite3`)** for persistent application data and stores uploaded report images in **`media_local/reports/`**.

The application can use **Gmail SMTP** for email notifications and password recovery when SMTP credentials are configured. Otherwise, Django falls back to the console email backend.

The **FR22 AI-Based Object Description** functionality uses **Ollama with the `gemma3:4b` model** in the local development environment. This functionality is currently disabled on the small AWS EC2 deployment because of the computational resources required by the vision model.

Web browsers also access **Google Fonts** through HTTPS to load the typography used by the BackToYou interface.

---
---

### 2.2. Implementation View

The implementation view represents the main software components of BackToYou and the dependency relationships between them.

BackToYou is organized primarily around two Django application components:

- **accounts:** responsible for user registration, authentication, password recovery and change, account management, administrator management, roles, account status, and access control.
- **reports:** responsible for Lost and Found reports, report creation and management, moderation, categories, contact messages, statistics, report flagging, moderation activity tracking, AI-assisted descriptions, advanced search, matching suggestions, report renewal, and in-app notifications.

The `reports` component depends on the `accounts` component for authenticated-user information and administrator authorization.

The AI-assisted object description functionality implemented in **FR22** communicates with **Ollama** through a local HTTP API. Ollama runs the `gemma3:4b` vision model and returns a suggested title, description, and category that the user can review before submitting a report.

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
            MatchingService["matching service<br/>FR41"]
            NotificationService["in-app notifications<br/>FR26"]
            ExpirationService["report lifecycle service<br/>FR45"]
        end
    end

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
    AIService -.->|Local HTTP API| Ollama

    Contact --> EmailService
    ReplyContact --> EmailService
    Confirmation --> EmailService
    PasswordReset --> Email
    EmailService -.-> Email

    Statistics --> StatisticsService
    Recent --> QueryService
    AdvancedSearch --> QueryService

    MatchSuggestions --> MatchingService
    ReviewNotification --> NotificationService
    Expiration --> ExpirationService
```

The component diagram shows the separation of responsibilities between the two main Django applications. The `accounts` component manages identity, authentication, roles, account administration, and password management, while the `reports` component manages the core Lost and Found functionality, moderation, statistics, communication, advanced search, matching, notifications, report lifecycle, report flagging, and AI-assisted descriptions.

Administrative report functionality depends on the authorization mechanisms provided by `accounts`, while FR22 uses the internal `ai_description.py` service to communicate with Ollama. Email-related functionality is supported through Django's email backend and can use Gmail SMTP when configured.



---

### 2.3. Data Model

The BackToYou data model represents the entities required to manage users, lost and found reports, categories, communication between users, community flags, and the moderation history.

The main entities are:

- **User:** represents registered EAFIT users and administrators. The `role` field distinguishes regular users from BackToYou administrators, and the account also records who last changed its role or status, and when.
- **Category:** represents the classification assigned to lost and found objects, such as Electronics, Keys or Clothing.
- **ItemReport:** represents lost and found item reports created by users. Every new report starts as `PENDING_REVIEW` and can become `ACTIVE`, `REJECTED` or `RECOVERED`. It stores who moderated it, when it was recovered, and an optional image.
- **ContactMessage:** represents messages sent by users to the creator of a specific report.
- **ReportFlag:** represents a notice sent by a community member about a published report that may be inappropriate (FR43). Each user can flag the same report only once.
- **ModerationLogEntry:** represents a permanent record of each moderation action taken by an administrator (FR44). It keeps a copy of the administrator's email and the report title, so the entry remains readable even if the report is deleted.

The relationships between these entities allow users to create reports, associate them with categories, manage report status, communicate about lost or found objects, flag inappropriate content, and keep a traceable moderation history:

- Deleting a user also deletes their reports, messages and flags.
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
        datetime created_at
        datetime updated_at
    }

    CONTACT_MESSAGE {
        bigint id PK
        bigint report_id FK "CASCADE"
        bigint sender_id FK "CASCADE"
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
| The current search experience could be improved with more specific filters by university location, helping users narrow down reports more efficiently. | Medium | The application currently allows users to browse reports by category and location information. More advanced location-based filtering is proposed as a future improvement. |
| The application does not currently notify users when a newly published item is similar to an item they previously reported as lost. | Medium | This functionality is not currently implemented. A future improvement would be to introduce a matching and notification system for similar lost and found reports. |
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

The AI-assisted object description functionality uses **Ollama** with the `gemma3:4b` vision model. Ollama runs as an external local service and is therefore not installed through `requirements.txt`.

### Local Installation

git clone https://github.com/Saritaruiz/BackToYou.git
cd BackToYou

---

## 5. Executive Project Infographic

The following infographic summarizes the most important aspects of BackToYou, including the problem addressed, the proposed solution, the main implemented features, the technology stack, and the final project results.

<img width="800" height="2000" alt="Infografía consejos de emprendimiento simple azul" src="https://github.com/user-attachments/assets/05d76a04-de23-4945-9c26-3c4a4bca0d1c" />

[[text](url)](https://canva.link/hxex6kfpcfvon22)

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
- Responsive and consistent user interface.

### Technology Stack

- **Backend:** Django 6.0.7
- **Language:** Python
- **Database:** SQLite
- **Frontend:** Django Templates, HTML and CSS
- **Image Management:** Pillow
- **Configuration:** python-dotenv
- **AI Integration:** Ollama with `gemma3:4b`
- **Deployment:** Amazon Web Services (AWS)
- **Version Control:** Git and GitHub

### Project Links

**Source Code Repository:**  
https://github.com/Saritaruiz/BackToYou

**Deployed Application:**  
[Insert AWS deployment URL]

---

## 6. Limitations and Future Work

The current version of BackToYou successfully implements the main workflows required for a centralized lost-and-found platform at Universidad EAFIT. However, as an MVP, the system still has technical and functional limitations that could be addressed in future versions.

### Technical Limitations

- The current deployment was designed mainly for academic demonstration and MVP validation rather than large-scale production use.
- The application does not currently include advanced scalability, high-availability, or load-balancing mechanisms.
- The current database solution is appropriate for the project scope, but a more robust database system would be preferable for a production environment with a larger number of users and reports.
- The AI-assisted description functionality depends on Ollama and the availability of the configured local vision model.
- Additional production-level monitoring, backup strategies, and security hardening would be required before using the platform at a university-wide scale.

### Functional Limitations

- The current search and filtering functionality could be expanded with more advanced filters and sorting options.
- Users do not currently receive automatic notifications when a newly published report is similar to an item they previously reported as lost.
- The internal communication functionality is currently limited and does not provide a complete conversation or reply workflow.
- Reports do not currently expire or provide users with an automatic renewal mechanism.
- The effectiveness of the platform has not yet been evaluated through long-term use by a large number of real users from the university community.

### Planned but Not Completed Features

The following requirements were planned but had not been completed at the time of Deliverable 4:

- **FR26 — In-App Report Review Notification:** Notify users inside the application about the result of the moderation process.
- **FR40 — Reply to Contact Messages:** Allow users to reply directly to messages related to reports.
- **FR41 — Lost and Found Match Suggestions:** Suggest possible matches between Lost and Found reports.
- **FR42 — Advanced Search Filters and Sorting:** Provide additional filtering and sorting options to improve report discovery.
- **FR45 — Report Expiration and Renewal:** Allow reports to expire after a defined period and provide users with the option to renew them.

Additionally, **NFR33 — Application Performance** is currently in progress.

Today, 5/11/2026, the following requirements planned for the Deliverable 4 are ready. Closed at the backlog.

### Future Enhancements

Future versions of BackToYou could include the following improvements:

- Implement automatic matching between Lost and Found reports based on categories, descriptions, locations, dates, and other relevant information.
- Send notifications when the system identifies a possible match for an item reported as lost.
- Expand the internal messaging system to support replies and more complete conversations between users.
- Add more advanced search filters, including specific university locations, report dates, categories, and sorting options.
- Implement report expiration and renewal mechanisms to prevent outdated reports from remaining active indefinitely.
- Improve application performance and scalability for a larger number of simultaneous users.
- Migrate to infrastructure and database services designed for production-scale use if the application is adopted by the university.
- Conduct broader usability testing with students and employees after deployment to identify additional improvements based on real-world usage.
- Introduce additional analytics to identify patterns in lost items, recovery rates, locations, and categories over longer periods of time.

---

## 7. Project Management

### 7.1. Backlog

[Insert the updated project backlog here.]

The backlog should include:

- Requirement identifier
- Requirement description
- Acceptance criteria
- Updated status
- Tasks
- Responsible team member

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
| October 19–23 | Octuber 20 | Implemented password recovery through email. | Corrected the remaining requirements based on the received feedback and revisions. | Organize the project documentation and prepare the deployment activities for Week 15. |
| October 26–30 | Octuber 27 | Worked on the deployment of the BackToYou application. | Organized and updated the project documentation for Deliverable 4. | Finalize deployment and consolidate the technical and project documentation for the final delivery. |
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