# Deliverable 1 — BackToYou

## Project Definition and Software Requirements Specification

| Project Information | Details |
|---------------------|---------|
| **Project** | BackToYou — University Lost and Found Web Application |
| **Team Members** | Isabel Acevedo Acosta and Sara Ruiz |
| **Course** | Proyecto Integrador 1 |
| **Institution** | Universidad EAFIT |
| **Version** | 1 |

---

# 1. Introduction

## 1.1 Product Perspective

BackToYou is a standalone web application designed for the EAFIT university community. It is not a component of a larger pre-existing system.

The application addresses the current use of informal and scattered communication channels, such as social media posts and messaging groups, for reporting and searching for lost and found items. BackToYou centralizes this information in a single web application.

Members of the EAFIT community who have an institutional email address ending in `@eafit.edu.co` may register as regular users. Administrators have additional permissions for moderating reports and managing the application.

![Product Perspective Diagram](https://github.com/user-attachments/assets/27a364e6-56c9-4aa3-bdc7-cfb7d751be32)

### System Interfaces

BackToYou operates as an independent web application and does not form part of another university information system.

### User Interfaces

The application is accessed through a web browser on desktop computers, tablets, and mobile devices.

The interface provides separate functions according to the authenticated user's role:

- Regular users can create, search, view, edit, and manage their own lost and found reports.
- Administrators can access moderation and management functions.

### Hardware Interfaces

Users require a device with:

- A modern web browser.
- Internet access.
- A camera or local image gallery when they want to attach a photograph to a report.

The quality of uploaded photographs depends on the user's device.

### Software Interfaces

BackToYou interacts with:

- A relational database for persistent storage.
- An email service for notifications.
- The EAFIT institutional email domain for account validation.

### Communication Interfaces

- Client-server communication occurs through HTTPS.
- Email notifications are sent through an email service.

### Memory and Storage Constraints

Uploaded images must comply with the file formats and maximum file size defined by the application to control storage usage.

### Operational Constraints

- The application is intended to operate during EAFIT's academic terms.
- Scheduled maintenance may be performed outside the university's regular operating hours.
- Only users with an email address ending in `@eafit.edu.co` may register.

### Site Adaptation Requirements

The application must use terminology, item categories, and visual elements appropriate for the EAFIT university community.

---

## 1.2 Product Functions

BackToYou allows registered regular users to:

- Register using an institutional email address ending in `@eafit.edu.co`.
- Log in to and log out of the web application.
- Create reports for lost items.
- Create reports for found items.
- Upload an image related to a report.
- Browse active lost and found reports.
- Search reports by keyword, category, or location.
- View the complete details of a report.
- Contact the creator of a report.
- Edit or delete their own reports.
- Mark their reports as recovered.
- View the history of reports they have created.
- Receive confirmation and email notifications related to report activity.

BackToYou allows administrators to:

- Access the administration panel.
- Review and moderate submitted reports.
- Approve, reject, or remove reports.
- Manage item categories.
- Manage registered user accounts.
- Manage administrator privileges when authorized.

---

## 1.3 User Characteristics

BackToYou defines two technical user roles: **Regular User** and **Administrator**.

| User Type | Characteristics |
|-----------|-----------------|
| **Regular User** | A member of the EAFIT community with an institutional email address ending in `@eafit.edu.co`. This group may include students, professors, employees, and security personnel. Users are expected to have basic-to-intermediate experience using web applications on desktop or mobile devices. They use the application to report, search for, and recover lost items. |
| **Administrator** | An authorized member of the EAFIT community responsible for report moderation, category management, user management, and application oversight. Administrators are expected to have intermediate experience using web administration interfaces. |

The application should follow standard web accessibility practices. No additional specialized accessibility requirements have been identified for the current scope of the project.

---

## 1.4 Limitations

### Regulatory Policies

Personal information collected by the application must be handled according to applicable Colombian personal data protection regulations.

### Institutional Access

Only members of the EAFIT community with an institutional email address ending in `@eafit.edu.co` may create an account.

### Hardware Limitations

- The application does not control the quality of the camera or image files provided by users.
- Users must have access to a device with an internet connection and a supported web browser.

### Interfaces with Other Applications

- Email notification delivery depends on an external email service.
- Account registration depends on validation of the EAFIT institutional email domain.

### Parallel Operation

The application does not need to operate in parallel with a previous lost and found system.

### Audit Functions

The application must retain traceable information about:

- Report status changes.
- Report moderation actions.
- The administrator responsible for each moderation action.

### Control Functions

Administrators may approve, reject, or remove reports that do not comply with the application's content rules.

### Quality Requirements

The application must remain functional during regular academic activity and periods of increased university use.

### Application Criticality

BackToYou is a non-critical support application. Service interruptions do not create a risk to human life or safety, but they may temporarily affect the university community's ability to report or recover lost items.

### Security Considerations

- Authentication credentials must be protected against unauthorized access.
- Personal contact information must not be publicly exposed.
- Functions restricted to administrators must not be accessible to regular users.

# 2. Specific Requirements

## 2.1 Functional Requirements

### Prioritized Requirements (20) — MoSCoW + Full Specification

**Priority Legend:** Must / Should / Could — assigned using MoSCoW combined with the Pareto principle (the Must set is the minimum functional core; Should completes the MVP; Could adds extra value).

---

## FR01 — User Registration

**Description:** As a university community member, I want to create an account using my institutional email, so that I can access the platform's features.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The user has a valid institutional email address and is not already registered.

### Main Flow

1. The user opens the registration form.
2. The user enters name, institutional email, and password.
3. The system validates the email format and domain.
4. The system creates the account and confirms registration.

### Acceptance Criteria

- Given a valid institutional email that is not registered, when the user submits the form, then the account is created and the user receives confirmation.
- Given an email that is already registered, when the user attempts to register, then the system displays an error message without creating a duplicate account.

### Postconditions

- A new user account exists and can be used to log in.

---

## FR02 — User Login

**Description:** As a registered user, I want to log in with my credentials, so that I can access my account and platform features.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The user has a registered account.

### Main Flow

1. The user enters email and password.
2. The system validates the credentials.
3. The system grants access to the authenticated session.

### Acceptance Criteria

- Given a valid email and password, when the user logs in, then the user gains access to their account.
- Given an incorrect email or password, when the user attempts to log in, then the system denies access and displays an error message.

### Postconditions

- The user has an active authenticated session.

---

## FR03 — Create Lost Item Report

**Description:** As a user, I want to report an item I have lost, so that other members of the community can help identify or return it.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The user is authenticated.

### Main Flow

1. The user selects **"Report Lost Item."**
2. The user enters description, category, date, and location.
3. The system saves the report with status **"active."**

### Acceptance Criteria

- Given that the user completes all required fields, when the user submits the form, then the report is published with **Active** status.
- Given that a required field is missing, when the user attempts to submit the form, then the system prevents submission and highlights the missing field.

### Postconditions

- A new lost item report is visible in the system.

---

## FR04 — Create Found Item Report

**Description:** As a user, I want to report an item I have found, so that its owner can identify and claim it.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The user is authenticated.

### Main Flow

1. The user selects **"Report Found Item."**
2. The user enters description, category, date, and location.
3. The system saves the report with status **"active."**

### Acceptance Criteria

- Given that the user completes all required fields, when the user submits the form, then the report is published with **Active** status.
- Given that a required field is missing, when the user attempts to submit the form, then the system prevents submission and highlights the missing field.

### Postconditions

- A new found item report is visible in the system.

---

## FR05 — Upload Item Image

**Description:** As a user creating a report, I want to attach a photo of the item, so that others can visually identify it.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The user is creating or editing a report.

### Main Flow

1. The user selects an image file from their device.
2. The system validates the file format and size.
3. The system attaches the image to the report.

### Acceptance Criteria

- Given a valid image file, when the user uploads it, then it is associated with the report.
- Given a file that exceeds the maximum allowed size or has an unsupported format, when the user attempts to upload it, then the system rejects the file and displays an error message.

### Postconditions

- The report displays the attached image.

---

## FR06 — Browse Reports

**Description:** As a user, I want to browse the list of published reports, so that I can look for items of interest.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- There are published reports in the system.

### Main Flow

1. The user opens the reports list view.
2. The system displays active reports with summary information.

### Acceptance Criteria

- Given that active reports exist, when the user opens the report list, then the system displays the title, category, and image for each report.
- Given that no active reports exist, when the user opens the report list, then the system displays an informative empty state.

### Postconditions

- None.


## FR07 — Search Items

**Description:** As a user, I want to search reports by keyword, category, or location, so that I can find relevant items faster.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The reports list is available.

### Main Flow

1. The user enters search criteria.
2. The system filters and returns matching reports.

### Acceptance Criteria

- Given search criteria that match existing reports, when the user performs the search, then the corresponding reports are displayed.
- Given search criteria that do not match any report, when the user performs the search, then the system indicates that no results were found.

### Postconditions

- None.

---

## FR08 — Contact Reporter

**Description:** As a user, I want to contact the person who created a report, so that I can coordinate the return of the item.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The user is viewing a report created by another user.

### Main Flow

1. The user selects **"Contact Reporter."**
2. The system provides a contact channel (message or contact details) without exposing unnecessary personal data.

### Acceptance Criteria

- Given an active report, when the user selects **Contact Reporter**, then the user can initiate communication with the report creator.
- Given a report marked as recovered, when the user attempts to contact the creator, then the system indicates that the item is no longer available.

### Postconditions

- A contact channel between the two users is established.

---

## FR09 — Administrator Login

**Description:** As an administrator, I want to log in with elevated privileges, so that I can access moderation and management functions.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The user has an administrator account.

### Main Flow

1. The administrator enters credentials.
2. The system validates the credentials and administrator role.
3. The system grants access to the administration panel.

### Acceptance Criteria

- Given valid administrator credentials, when the administrator logs in, then access to the administration panel is granted.
- Given a user without the administrator role, when the user attempts to access the administration panel, then the system denies access.

### Postconditions

- The administrator has an active session with elevated privileges.

---

## FR10 — Moderate Reports

**Description:** As an administrator, I want to review, approve, or remove reports, so that published content complies with platform guidelines.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | 1 |
| **Responsible** | To be defined |

### Preconditions

- The administrator is authenticated.
- Reports pending review exist.

### Main Flow

1. The administrator opens the moderation queue.
2. The administrator reviews a report.
3. The administrator approves or removes the report.

### Acceptance Criteria

- Given a pending report, when the administrator approves it, then the report is published.
- Given a report that violates the platform guidelines, when the administrator removes it, then it is no longer visible to users.

### Postconditions

- The moderated report's status is updated accordingly.

---

## FR11 — Edit Report

**Description:** As a user, I want to edit my own report, so that I can correct or update its information.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | 2 |
| **Responsible** | To be defined |

### Preconditions

- The user is authenticated.
- The user is the owner of the report.

### Main Flow

1. The user opens their report and selects **"Edit."**
2. The user updates the desired fields.
3. The system saves the changes.

### Acceptance Criteria

- Given that the user is the creator of the report, when the user edits and saves the changes, then the report information is updated.
- Given that the user is not the creator of the report, when the user attempts to edit it, then the system denies the action.

### Postconditions

- The report reflects the updated information.

---

## FR12 — Delete Report

**Description:** As a user, I want to delete my own report, so that I can remove it when it is no longer relevant.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | 2 |
| **Responsible** | To be defined |

### Preconditions

- The user is authenticated.
- The user is the owner of the report.

### Main Flow

1. The user selects **"Delete"** on their report.
2. The system requests confirmation.
3. The system removes the report.

### Acceptance Criteria

- Given that the user confirms the deletion, when the user submits the request, then the report is no longer available.
- Given that the user cancels the confirmation, when prompted, then the report remains unchanged.

### Postconditions

- The report no longer appears in report listings.

---

## FR13 — Mark Item as Recovered

**Description:** As a user, I want to mark my report as recovered, so that others know the item is no longer available.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | 2 |
| **Responsible** | To be defined |

### Preconditions

- The user is the owner of an active report.

### Main Flow

1. The user selects **"Mark as Recovered."**
2. The system updates the report status.

### Acceptance Criteria

- Given an active report owned by the user, when the user marks it as recovered, then its status changes to **Recovered**.
- Given a report already marked as recovered, when it is viewed, then it cannot be marked as recovered again using the same action.

### Postconditions

- The report status is updated to **Recovered** and is reflected accordingly in report listings.

---

## FR14 — Manage Categories

**Description:** As an administrator, I want to create, edit, or remove item categories, so that reports can be classified consistently.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | 2 |
| **Responsible** | To be defined |

### Preconditions

- The administrator is authenticated.

### Main Flow

1. The administrator opens the category management section.
2. The administrator adds, edits, or removes a category.
3. The system saves the changes.

### Acceptance Criteria

- Given a valid category name, when the administrator creates it, then it becomes available for classifying reports.
- Given a category that is currently in use, when the administrator attempts to delete it, then the system warns about associated reports before confirming the deletion.

### Postconditions

- The category list is updated.

## FR15 — Email Notifications

**Description:** As a user, I want to receive email notifications about relevant activity on my reports, so that I stay informed without checking the platform constantly.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | 2 |
| **Responsible** | To be defined |

### Preconditions

- The user has a valid registered email.
- A notification-triggering activity occurs.

### Main Flow

1. A relevant event occurs (e.g., contact received, report moderated).
2. The system sends an email notification to the affected user.

### Acceptance Criteria

- Given a relevant event related to one of the user's reports, when it occurs, then the user receives an email notification.
- Given a failure while sending the email, when it occurs, then the system logs the error without interrupting the main workflow.

### Postconditions

- The user is informed of the relevant activity via email.

---

## FR16 — Report History

**Description:** As a user, I want to view the history of my past reports, so that I can track items I have reported over time.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | 2 |
| **Responsible** | To be defined |

### Preconditions

- The user is authenticated.
- The user has created at least one report.

### Main Flow

1. The user opens **"My Reports."**
2. The system displays all reports created by the user, including their status.

### Acceptance Criteria

- Given that the user has previous reports, when the user opens the report history, then all reports are listed with their current status.
- Given that the user has no previous reports, when the user opens the report history, then the system displays an informative empty state.

### Postconditions

- None.

---

## FR17 — Report Confirmation

**Description:** As a user, I want to receive confirmation after submitting a report, so that I know it was successfully published.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | 2 |
| **Responsible** | To be defined |

### Preconditions

- The user has submitted a report form.

### Main Flow

1. The system validates and saves the report.
2. The system displays a confirmation message to the user.

### Acceptance Criteria

- Given a successfully submitted report, when it is saved, then the user sees a confirmation message.
- Given an error while saving the report, when it occurs, then the user sees a specific error message.

### Postconditions

- None.

---

## FR18 — Responsive Interface

**Description:** As a user, I want to use the platform from both desktop and mobile browsers, so that I can report or search for items from any device.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | 2 |
| **Responsible** | To be defined |

### Preconditions

- The user accesses the platform from a supported browser.

### Main Flow

1. The user opens the platform on a supported device.
2. The system renders the interface adapted to the screen size.

### Acceptance Criteria

- Given access from a mobile device, when the platform loads, then the interface adapts without losing functionality.
- Given access from a desktop browser, when the platform loads, then the interface makes efficient use of the available screen space without overflowing elements.

### Postconditions

- None.

---

## FR19 — Student Role Management

**Description:** As an administrator, I want to manage student user accounts and permissions, so that access remains appropriate to their role.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | 3 |
| **Responsible** | To be defined |

### Preconditions

- The administrator is authenticated.
- Student accounts exist.

### Main Flow

1. The administrator opens the user management section.
2. The administrator views or modifies a student's account status or permissions.

### Acceptance Criteria

- Given an existing student account, when the administrator modifies its status, then the changes are reflected in the user's permissions.
- Given an attempt to assign an unauthorized role, when it occurs, then the system rejects the action.

### Postconditions

- The student account reflects the updated permissions.

---

## FR20 — Administrator Role Management

**Description:** As an administrator, I want to manage other administrator accounts, so that platform oversight responsibilities can be delegated securely.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | 3 |
| **Responsible** | To be defined |

### Preconditions

- The administrator has permission to manage other administrators.

### Main Flow

1. The administrator opens the administrator management section.
2. The administrator adds, edits, or revokes another administrator's access.

### Acceptance Criteria

- Given an eligible user, when the administrator grants the administrator role, then the user gains access to the administration panel.
- Given the last active administrator, when an attempt is made to revoke that administrator's access, then the system prevents the action to avoid leaving the platform without administrative oversight.

### Postconditions

- The administrator list reflects the updated access.

## Additional Requirements in the Backlog (Not Included in the Top 20 Prioritized Requirements)

The following requirements remain in the GitHub Backlog for future sprints but are **not** included in the 20 prioritized requirements for this delivery.

| ID | Title | Priority |
|----|-------|----------|
| FR21 | Dashboard Statistics | Won't (for now) |
| FR22 | AI-Based Object Description | Won't (for now) |
| FR23 | Description Method Selection | Won't (for now) |
| FR24 | Recent Reports Feed | Won't (for now) |
| FR25 | Lost Item Statistics Dashboard | Won't (for now) |
| FR26 | Report Review Notification | Won't (for now) |

---

# 2.2 Usability Requirements

| ID | Requirement |
|----|-------------|
| **UR01** | A first-time user shall be able to complete registration in **3 steps or fewer**, within **2 minutes**, without external assistance. |
| **UR02** | The system shall return search results within **3 seconds** for at least **95%** of queries under normal load. |
| **UR03** | A user shall be able to create a report, including a photo, in **5 minutes or less** on their first attempt, without external guidance. |
| **UR04** | The interface shall remain fully functional and legible across screen widths from **360 px to 1920 px**. |
| **UR05** | At least **90%** of users shall correctly identify whether a report is active or recovered without additional explanation, measured through a usability test. |
| **UR06** | The visual identity (colors, typography, and logo) shall remain consistent with **EAFIT's institutional branding guidelines** across all platform pages, verified through a design compliance checklist. |

---

# 2.3 Logical Database Requirements

| ID | Requirement |
|----|-------------|
| **DR01** | The system shall store user records containing: full name, institutional email, role (student, staff, or administrator), password hash, and registration date. |
| **DR02** | The system shall store item report records containing: type (lost/found), title, description, category, date, location, status (active/recovered), reference to the reporting user, and associated image(s). |
| **DR03** | The system shall store image attachments linked to their corresponding report, retrievable individually by report reference. |
| **DR04** | The system shall enforce referential integrity such that a report cannot exist without a valid reference to its reporting user. |
| **DR05** | The system shall retain report records for a minimum of **6 months** after being marked as recovered, to support history and audit needs. |
| **DR06** | The system shall log moderation actions (approval, rejection, removal) with a reference to the administrator who performed the action and a timestamp. |-----------------------------------------------------------------------------------------------------------------------------------------------

# 3. Video

Add the link to the project video.

Accepted platforms:

- YouTube
- Vimeo

## Requirements

- All team members must appear in the video.
- Duration: **5–7 minutes**

## Video Content

- Project or team name
- Problem / Opportunity / Need
- Team members
- Proposed solution (Value Proposition)
- Top 10 prioritized functional requirements

---

# 4. Project Management

## GitHub Project

Create the project repository in GitHub and record the Sprint 1 requirements.

---

## Weekly Meetings

Each team member should answer:

1. What did you do last week?
2. What are you going to do this week?
3. Are there any obstacles?

---

## Sprint Retrospective

The team should answer:

### Continue Doing

Best practices that should continue.

### Start Doing

Process improvements that should be introduced.

### Stop Doing

Practices, bottlenecks, or problems that should be eliminated.