> **Historical record.** This page shows the project at the time of this delivery (Sprint 2), and it uses RF, the earlier prefix of FR. The current state is in the [specification](https://github.com/Saritaruiz/BackToYou/wiki/Deliverable-1:-Project-definition-and-Software-Requirements-Specification) and in [Deliverable 4](https://github.com/Saritaruiz/BackToYou/wiki/Deliverable-4:-PMV---Documentation).

# 1. Architecture & Data

## 1.1. Deployment Diagram

The deployment diagram illustrates the integration between the system's software components, hardware infrastructure, and networks.
https://app.diagrams.net/
<img width="1190" height="802" alt="Deployment Diagram BTY" src="https://github.com/user-attachments/assets/1fe1be0f-783b-4e9b-90cb-bd65b26c9cf9" />


---

## 1.2. Component Diagram

The component diagram presents the main software modules of the system and their dependencies and integration relationships.
https://www.plantuml.com/plantuml/uml/
<img width="917" height="1063" alt="Component Diagram BTY" src="https://github.com/user-attachments/assets/af95b634-252d-4bd5-b8ea-7c3f7f38e7ad" />

---

## 1.3. Data Model

The relational database model represents the main entities, attributes, relationships, and constraints required by the system.
```mermaid
erDiagram
    USER ||--o{ ITEM_REPORT : "creates"
    USER ||--o{ ITEM_REPORT : "moderates"
    USER ||--o{ CONTACT_MESSAGE : "sends"
    CATEGORY ||--o{ ITEM_REPORT : "classifies"
    ITEM_REPORT ||--o{ CONTACT_MESSAGE : "receives"

    USER {
        bigint id PK
        varchar(150) username UK "institutional email"
        varchar(254) email
        varchar(150) first_name "full name"
        varchar(128) password "hashed"
        varchar(20) role "REGULAR_USER | ADMINISTRATOR"
        boolean is_active
        datetime date_joined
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
```
---

# 2. Mockups

This section presents the mockups for the solution, reflecting the requirements addressed during Sprint 2.

The mockups define the main content groups, information structure, and basic user-interface interactions.

## 2.1. Edit Report

<img width="1917" height="980" alt="image" src="https://github.com/user-attachments/assets/e1a2ce87-9e46-45d4-b5de-dead8f1e1776" />

**Purpose:**  
Allow the report's creator to correct or update the item's information after publishing it, without altering its current moderation status.

**Main elements:**
- Navigation bar (persistent across all authenticated screens)
- Page title indicating the report type being edited ("Edit Lost Item Report")
- Status notice confirming the report will keep its current status after saving
- Pre-filled form fields: title, description, category, event date, location, and image
- Primary action button ("Save Changes")
- Secondary link back to the report list

**User interaction:**
The user modifies one or more fields and submits the form. If the data is valid, the system saves the changes and redirects to the report's detail (when Active) or to the report list (for any other status), always preserving the original status. If the data is invalid, the form is redisplayed with the entered values intact and inline error messages next to the affected fields.

# 2.2. Delete Report

<img width="1917" height="966" alt="image" src="https://github.com/user-attachments/assets/c7a86775-a301-4085-ae3b-2be5e19d7963" />

**Purpose:**  
Ask the report's creator for explicit confirmation before permanently deleting a report, since the action is irreversible and also removes any contact messages associated with it.

**Main elements:**
- Navigation bar (persistent across all authenticated screens)
- Page title naming the specific report to be deleted ("Delete "Bufanda gris"?")
- Warning text explaining the consequences of the action (irreversible, removes contact messages)
- Summary metadata of the report: type, status, and date
- Destructive primary action button ("Delete permanently")
- Secondary text link to cancel and return to the report list

**User interaction:**
The user reviews the report summary and either confirms by clicking "Delete permanently" — which submits a POST request that removes the report and its associated messages, then redirects to the report list — or cancels by clicking "Cancel," which returns to the list without any change. Opening this page never deletes the report by itself; only the confirmed submission does.

---
2.3. Mark as Recovered

## 2.3. Mark as Recovered

<img width="1917" height="967" alt="image" src="https://github.com/user-attachments/assets/7c024848-7233-4e9b-b012-a1e36b7a1ff1" />

**Purpose:**  
Let the report's creator declare that the item was recovered, ending its public visibility and closing the search or return process.

**Main elements:**
- Navigation bar (persistent across all authenticated screens)
- Page title naming the specific report ("Mark "Bufanda gris" as recovered?")
- Explanatory text describing the consequences: the report leaves the public list, other users can no longer contact the creator about it, and it remains in the report history
- Summary metadata of the report: type, location, and current status
- Primary confirmation button ("Mark as recovered")
- Secondary text link to cancel and return to the report's detail page

**User interaction:**
The user reviews the report summary and either confirms by clicking "Mark as recovered" — which submits a POST request that changes the report's status to Recovered and redirects to the report list — or cancels by clicking "Cancel," which returns to the report detail with the status unchanged. This action is only reachable from an Active report; opening the page never changes the status by itself.

---
## 2.4. My Reports

<img width="1917" height="967" alt="image" src="https://github.com/user-attachments/assets/15fc0719-827d-4dfb-b53a-1e27fb9a2e23" />

**Purpose:**  
Give the user a single place to review every report they have created, regardless of its status, and reach the actions available for each one.

**Main elements:**
- Navigation bar (persistent across all authenticated screens)
- Page heading ("My Reports") with a short description
- A card grid, one card per report, each showing: item image, status pill (Pending Review, Active, Recovered, or Rejected), title, type, category, location, date, and a short description
- Per-card action buttons, shown conditionally based on the report's status: "View Details," "Edit," "Mark as Recovered," and "Delete"
- An empty state, shown only when the user has not created any reports yet, with two shortcuts to report a lost or a found item

**User interaction:**
The user scans their reports by status at a glance and selects an action button on any card to view its full detail, edit it, mark it as recovered, or delete it. Which actions appear depends on the report's current status — for example, "Mark as Recovered" only appears on an Active report, and "Edit" is hidden on a Rejected one. No action is taken by simply viewing this page.

---

2.5. Report Detail

## 2.5. Report Detail

<img width="1917" height="876" alt="image" src="https://github.com/user-attachments/assets/c14a20ac-53cc-426d-abaf-6465fd7f8588" />

**Purpose:**  
Show the complete information of a single report and surface exactly the actions that the current visitor is allowed to take on it — whether they are its creator or another user.

**Main elements:**
- Navigation bar (persistent across all authenticated screens)
- Item image, status pill, and title
- Metadata grid: type, category, location, date, and status
- Full item description
- "Messages about this report" section, visible only to the report's creator when the report has received at least one contact message, showing each sender's email and the message text
- A row of contextual action buttons: "Edit Report," "Mark as Recovered," "Delete Report," "Contact Reporter"
- A "back" link that adapts to the viewer: "Back to my reports" for the creator, "Back to reports" for anyone else

**User interaction:**
The set of visible actions is computed per visitor: the creator sees Edit, Mark as Recovered (only if Active), and Delete, plus any received contact messages; any other authenticated user sees "Contact Reporter" instead, to start a conversation with the creator. Selecting an action navigates to its corresponding screen (edit form, delete confirmation, recovery confirmation, or the contact form). Viewing this page never modifies the report.

---

2.6. Manage Categories
Como esta pantalla tiene dos vistas (lista + formulario), incluyo ambas dentro de la misma sección, tal como acordamos:


## 2.6. Manage Categories

<img width="1915" height="1010" alt="image" src="https://github.com/user-attachments/assets/474dad94-a010-4499-93d7-31e8f769eee0" />
<img width="1917" height="881" alt="image" src="https://github.com/user-attachments/assets/cfab1ff5-b5ea-4ee3-adbc-c5b23fc4e704" />

**Purpose:**  
Allow an administrator to maintain the catalogue of item categories that regular users select from when creating a report, keeping classification consistent across the platform.

**Main elements:**
- Navigation bar (persistent across all authenticated screens)
- "Administrator" role pill and page heading ("Categories")
- "New Category" primary button and a link back to the administration panel
- A table listing every existing category by name, with "Edit" and "Delete" actions per row
- An empty state, shown only when no categories exist yet, prompting the administrator to create one
- The category form (create/edit), reached from "New Category" or "Edit": a single name field, a submit button, and a link back to the list

**User interaction:**
The administrator reviews the category table and can create a new category, edit an existing one's name, or delete one. Deleting a category that is still referenced by at least one report is blocked: the system shows an error message instead of removing it, so no report is ever left unclassified. This section is only reachable by users with the Administrator role; a regular user attempting to access it is denied.

---

# 3. Repository

The project repository contains the source code, documentation, dependencies, and development history of the project.

## 3.1. Repository
https://github.com/Saritaruiz/BackToYou.git

## 3.2. Project Structure

## 3.2. Project Structure

```text
BackToYou/
├── accounts/                     # User registration, login, roles (RF01, RF02, RF09)
│   ├── migrations/
│   ├── templates/accounts/
│   │   ├── administration.html
│   │   ├── login.html
│   │   └── register.html
│   ├── admin.py
│   ├── decorators.py             # administrator_required
│   ├── forms.py
│   ├── models.py                 # User (extends AbstractUser)
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── reports/                      # Core domain: item reports (RF03–RF18)
│   ├── management/commands/
│   │   └── seed_demo.py          # Populates categories, users and sample reports
│   ├── migrations/
│   ├── templates/reports/        # One template per screen
│   ├── tests/                    # One test module per requirement
│   │   ├── test_sprint1.py
│   │   ├── test_rf11_edit_report.py
│   │   ├── test_rf12_delete_report.py
│   │   ├── test_rf13_mark_recovered.py
│   │   ├── test_rf14_manage_categories.py
│   │   ├── test_rf15_email_notifications.py
│   │   ├── test_rf16_report_history.py
│   │   ├── test_rf17_submission_confirmation.py
│   │   └── test_rf18_view_report_details.py
│   ├── views/                    # Split by responsibility, not one monolithic file
│   │   ├── public.py             # Browse, search, detail, contact (RF06–RF08, RF18)
│   │   ├── create.py             # Create Lost/Found (RF03–RF05, RF17)
│   │   ├── owner.py              # Edit, delete, recover, history (RF11–RF13, RF16)
│   │   ├── moderation.py         # Approve/reject (RF10)
│   │   └── categories.py         # Manage categories (RF14)
│   ├── admin.py
│   ├── cleanup.py                # Deletes orphaned images on edit/delete
│   ├── decorators.py             # report_owner_required
│   ├── email_notifications.py    # RF15
│   ├── forms.py
│   ├── models.py                 # Category, ItemReport, ContactMessage
│   └── urls.py
│
├── backtoyou/                    # Project configuration
│   ├── settings.py
│   ├── test_settings.py          # Fast password hasher for the test suite
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── templates/                    # Shared, project-wide templates
│   ├── base.html
│   ├── home.html
│   ├── 403.html
│   └── 404.html
│
├── static/css/
│   └── styles.css                # Single stylesheet, institutional color palette
│
├── manage.py
├── requirements.txt
└── README.md

```

# 4. video
URL: 

# 5. Project management
## Weekly Meetings:

<img width="738" height="1600" alt="Weekly meetings BTY" src="https://github.com/user-attachments/assets/59584642-818e-4227-81c6-c1e967a0cbee" />

## Weekly Meeting — Isabel Acevedo Acosta

### What did you do last week?

Last week, I completed my Sprint 2 requirements: RF14 Manage Categories, RF15 Email Notifications, and RF17 Report Submission Confirmation.

I also reviewed and tested the requirements implemented by Sara: RF11 Edit Report, RF12 Delete Report, RF13 Mark Item as Recovered, RF16 Report History, and RF18 View Report Details.

Besides that, I worked on the deployment diagram and the component diagram for the project documentation, and I reviewed that the new Sprint 2 functionality did not break the requirements from Sprint 1.

### What are you going to do this week?

This week, I am going to finish the documentation for Deliverable 2, especially the architecture diagrams and the GitHub Wiki.

I also want to do a final review of the complete application with Sara, verify that the requirements from both Sprint 1 and Sprint 2 are working correctly, and make sure the repository and documentation are ready for delivery.

### Are there any obstacles in the way?

At the moment, there are no major blockers.

The main challenge is keeping the documentation and diagrams consistent with the actual implementation, especially because the project has grown a lot between Sprint 1 and Sprint 2.

Another challenge is making sure the work developed by both team members integrates correctly and that changes in one requirement do not affect previous functionality.


## Weekly Meeting — Sara Ruiz

### What did you do last week?

Last week, Sara completed her Sprint 2 requirements: RF11 Edit Report, RF12 Delete Report, RF13 Mark Item as Recovered, RF16 Report History, and RF18 View Report Details.

She implemented the functionality that allows users to manage their own reports after creation, including editing them, deleting them, marking active items as recovered, viewing their report history, and accessing report details depending on the report status and ownership.

She also added tests for these requirements and verified that they integrated correctly with the functionality already implemented in Sprint 1.

### What are you going to do this week?

This week, Sara is going to help with the final review of the application and the Sprint 2 delivery.

She will also help verify that the implemented requirements work correctly together and review the documentation and repository before submission.

### Are there any obstacles in the way?

At the moment, there are no major blockers.

The main challenge is making sure all the Sprint 2 functionality works correctly together and that the final documentation accurately represents what was actually implemented.


## Sprint Retrospective

### What should we continue to do?

We should continue dividing the requirements clearly between the two team members. In Sprint 2, this worked well because Sara focused on RF11, RF12, RF13, RF16, and RF18, while Isabel worked on RF14, RF15, and RF17.

This helped us work in parallel without duplicating tasks.

We should also continue testing each requirement individually after implementing it and then testing the complete application to make sure new changes do not break functionality from previous sprints.

Another practice we should continue is using GitHub and commits to keep track of the changes made during development.

### What should we start doing?

We should start updating the documentation at the same time that we implement each requirement instead of leaving most of the documentation for the end of the sprint.

We should also start reviewing the architecture diagrams earlier, because the application structure changes as new requirements are added.

Another improvement would be to keep configuration files such as `requirements.txt` updated from the beginning, so that cloning and running the project is easier for both team members.

We should also start doing short integration reviews during the sprint, especially after both team members finish a group of requirements, instead of waiting until the end to test everything together.

### What should we stop doing?

We should stop leaving documentation, diagrams, and repository organization until the final part of the sprint, because it creates additional work close to the delivery date.

We should also avoid making changes without first checking how they affect functionality developed by the other team member or requirements from previous sprints.

Another thing we should avoid is relying too much on local project configurations without documenting them, because this can create problems when another team member clones and runs the repository.
