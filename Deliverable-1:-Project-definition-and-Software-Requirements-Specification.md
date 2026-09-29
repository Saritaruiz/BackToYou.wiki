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

The specific requirements define the functions, quality characteristics, and data constraints that BackToYou must satisfy.

Each requirement is identified with a unique code:

- **FR:** Functional Requirement
- **UR:** Usability Requirement
- **DR:** Logical Database Requirement

The requirements describe what the web application must provide without defining a particular implementation technology.

---

## 2.1 Functional Requirements

Functional requirements describe the actions and services that BackToYou must provide to regular users and administrators.

### Requirements Prioritization — MoSCoW

The functional requirements were prioritized using the **MoSCoW method**.

| Priority | Description |
|----------|-------------|
| **Must** | Essential requirements required for the core operation of the application. |
| **Should** | Important requirements that provide significant value but may be implemented after the essential functionality. |
| **Could** | Desirable requirements that provide additional value but are not essential for the first operational version. |
| **Won't for now** | Requirements intentionally deferred to a future release. |

### Prioritized Functional Requirements

| ID | Functional Requirement | Priority | Sprint |
|----|------------------------|----------|--------|
| FR01 | User Registration | Must | Sprint 1 |
| FR02 | User Login | Must | Sprint 1 |
| FR03 | Create Lost Item Report | Must | Sprint 1 |
| FR04 | Create Found Item Report | Must | Sprint 1 |
| FR05 | Upload Item Image | Must | Sprint 1 |
| FR06 | Browse Reports | Must | Sprint 1 |
| FR07 | Search Items | Must | Sprint 1 |
| FR08 | Contact Reporter | Must | Sprint 1 |
| FR09 | Access Administration Panel | Must | Sprint 1 |
| FR10 | Moderate Reports | Must | Sprint 1 |
| FR11 | Edit Report | Should | Sprint 2 |
| FR12 | Delete Report | Should | Sprint 2 |
| FR13 | Mark Item as Recovered | Should | Sprint 2 |
| FR14 | Manage Categories | Should | Sprint 2 |
| FR15 | Email Notifications | Should | Sprint 2 |
| FR16 | Report History | Should | Sprint 2 |
| FR17 | Report Submission Confirmation | Should | Sprint 2 |
| FR18 | View Report Details | Should | Sprint 2 |
| FR19 | Manage User Accounts | Could | Sprint 3 |
| FR20 | Manage Administrator Accounts | Could | Sprint 3 |

### Sprint Distribution

#### Sprint 1 — Core Functionality

- FR01 — User Registration
- FR02 — User Login
- FR03 — Create Lost Item Report
- FR04 — Create Found Item Report
- FR05 — Upload Item Image
- FR06 — Browse Reports
- FR07 — Search Items
- FR08 — Contact Reporter
- FR09 — Access Administration Panel
- FR10 — Moderate Reports

#### Sprint 2 — Report Management and Communication

- FR11 — Edit Report
- FR12 — Delete Report
- FR13 — Mark Item as Recovered
- FR14 — Manage Categories
- FR15 — Email Notifications
- FR16 — Report History
- FR17 — Report Submission Confirmation
- FR18 — View Report Details

#### Sprint 3 — Account Administration

- FR19 — Manage User Accounts
- FR20 — Manage Administrator Accounts

---

### Functional Requirements Specification

Each functional requirement includes:

- Description
- Priority
- Assigned sprint
- Responsible team member
- Preconditions
- Main flow
- Acceptance criteria
- Postconditions
---
## FR01 — User Registration

**Description:** As a member of the EAFIT community, I want to register using my institutional email address, so that I can access the functions available to regular users.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user has an institutional email address ending in `@eafit.edu.co`.
- The institutional email address is not associated with an existing account.

### Main Flow

1. The user opens the registration form.
2. The user enters their full name, institutional email address, and password.
3. The user submits the registration form.
4. The system validates that the required fields have been completed.
5. The system validates that the email address ends in `@eafit.edu.co`.
6. The system verifies that the email address is not already registered.
7. The system creates the account with the Regular User role.
8. The system displays a registration confirmation message.

### Acceptance Criteria

- Given an unregistered email address ending in `@eafit.edu.co`, when the user submits all required information, then the system creates a Regular User account.
- Given an email address that does not end in `@eafit.edu.co`, when the user submits the registration form, then the system rejects the registration and displays an institutional email validation message.
- Given an email address that is already registered, when the user submits the registration form, then the system does not create a duplicate account and displays an error message.
- Given one or more empty required fields, when the user submits the registration form, then the system prevents registration and identifies the incomplete fields.

### Postconditions

- A new Regular User account is stored in the system.
- The registered user can use their credentials to log in.

---
## FR02 — User Login

**Description:** As a registered user, I want to log in using my credentials, so that I can access the functions associated with my role.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user has a registered account.
- The user's account is active.

### Main Flow

1. The user opens the login form.
2. The user enters their institutional email address and password.
3. The user submits the login form.
4. The system validates the submitted credentials.
5. The system identifies the role associated with the account.
6. The system starts an authenticated session.
7. The system grants access to the functions associated with the user's role.

### Acceptance Criteria

- Given valid credentials for an active Regular User account, when the user submits the login form, then the system starts a Regular User session.
- Given valid credentials for an active Administrator account, when the user submits the login form, then the system starts an Administrator session.
- Given an incorrect email address or password, when the user submits the login form, then the system denies access and displays an authentication error message.
- Given an inactive account, when the user submits valid credentials, then the system denies access and displays an account status message.
- Given one or more empty required fields, when the user submits the login form, then the system prevents the login attempt and identifies the incomplete fields.

### Postconditions

- The authenticated user has an active session.
- The user can access only the functions authorized for their assigned role.

---
## FR03 — Create Lost Item Report

**Description:** As a Regular User, I want to create a lost item report, so that other members of the EAFIT community can help me locate the item.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated as a Regular User or Administrator.
- The user has access to the report creation function.
- At least one item category is available in the system.

### Main Flow

1. The user selects the option to create a lost item report.
2. The system displays the lost item report form.
3. The user enters the report title.
4. The user enters the item description.
5. The user selects an item category.
6. The user enters the date when the item was lost.
7. The user enters the location where the item was lost.
8. The user submits the report.
9. The system validates the required information.
10. The system creates the report as a Lost Item report.
11. The system assigns the initial status defined for a newly submitted report.

### Acceptance Criteria

- Given an authenticated user who completes all required fields, when the report is submitted, then the system creates a Lost Item report.
- Given a successfully created report, when the system stores it, then the report is associated with the authenticated user who created it.
- Given a successfully created report, when the system stores it, then its type is recorded as Lost.
- Given one or more missing required fields, when the user submits the form, then the system prevents report creation and identifies the incomplete fields.
- Given an invalid report date, when the user submits the form, then the system rejects the value and displays a validation message.

### Postconditions

- A new Lost Item report exists in the system.
- The report is associated with its creator.
- The report contains its title, description, category, date, location, type, and current status.

---
## FR04 — Create Found Item Report

**Description:** As a Regular User, I want to create a found item report, so that the owner can identify and recover the item.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated as a Regular User or Administrator.
- The user has access to the report creation function.
- At least one item category is available in the system.

### Main Flow

1. The user selects the option to create a found item report.
2. The system displays the found item report form.
3. The user enters the report title.
4. The user enters the item description.
5. The user selects an item category.
6. The user enters the date when the item was found.
7. The user enters the location where the item was found.
8. The user submits the report.
9. The system validates the required information.
10. The system creates the report as a Found Item report.
11. The system assigns the initial status defined for a newly submitted report.

### Acceptance Criteria

- Given an authenticated user who completes all required fields, when the report is submitted, then the system creates a Found Item report.
- Given a successfully created report, when the system stores it, then the report is associated with the authenticated user who created it.
- Given a successfully created report, when the system stores it, then its type is recorded as Found.
- Given one or more missing required fields, when the user submits the form, then the system prevents report creation and identifies the incomplete fields.
- Given an invalid report date, when the user submits the form, then the system rejects the value and displays a validation message.

### Postconditions

- A new Found Item report exists in the system.
- The report is associated with its creator.
- The report contains its title, description, category, date, location, type, and current status.

---
## FR05 — Upload Item Image

**Description:** As a user creating or editing a report, I want to attach an image of the item, so that other users can identify it visually.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user is creating a report or editing a report they are authorized to modify.
- The user has access to an image stored on their device.

### Main Flow

1. The user selects the option to attach an image.
2. The user selects an image from their device.
3. The system validates the image format.
4. The system validates the image file size.
5. The system associates the valid image with the report.
6. The system displays the selected image as part of the report form.

### Acceptance Criteria

- Given an image with a supported format and an allowed file size, when the user uploads it, then the system associates the image with the report.
- Given an unsupported file format, when the user attempts to upload it, then the system rejects the file and displays a format validation message.
- Given an image that exceeds the maximum allowed file size, when the user attempts to upload it, then the system rejects the file and displays a size validation message.
- Given a valid attached image, when the report is saved, then the image remains associated with that report.
- Given an image upload failure, when the system cannot associate the image with the report, then the system informs the user and does not display the upload as successful.

### Postconditions

- A valid uploaded image is associated with the corresponding report.
- The image can be displayed when users view the report.

---

## FR06 — Browse Reports

**Description:** As a Regular User, I want to browse approved lost and found reports, so that I can identify items that may be relevant to me.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- At least one report with Active status exists in the system.

### Main Flow

1. The user opens the reports section.
2. The system retrieves reports with Active status.
3. The system displays summary information for each report.
4. The user browses the available reports.

### Acceptance Criteria

- Given that Active reports exist, when the user opens the reports section, then the system displays the available Active reports.
- Given a report with Pending Review status, when the user opens the reports section, then the report is not displayed.
- Given a report with Rejected status, when the user opens the reports section, then the report is not displayed.
- Given that no Active reports exist, when the user opens the reports section, then the system displays an informative empty state.

### Postconditions

- The user can view the list of publicly available reports.

## FR07 — Search Items

**Description:** As a Regular User, I want to search approved reports using relevant criteria, so that I can find lost or found items more efficiently.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The reports section is available.

### Main Flow

1. The user enters a keyword, category, or location.
2. The user submits the search criteria.
3. The system searches among reports with Active status.
4. The system displays the matching reports.

### Acceptance Criteria

- Given search criteria that match one or more Active reports, when the user performs the search, then the system displays the matching reports.
- Given search criteria that do not match any Active report, when the user performs the search, then the system displays an informative no-results message.
- Given a report with Pending Review or Rejected status, when the user performs a search, then the report is excluded from the results.
- Given empty search criteria, when the user performs the search, then the system displays the complete list of Active reports.

### Postconditions

- The user can view the reports that match the submitted criteria.
---

## FR08 — Contact Reporter

**Description:** As a Regular User, I want to contact the creator of an approved report, so that I can coordinate the identification or return of an item.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The report has Active status.
- The report was created by another user.

### Main Flow

1. The user opens an Active report.
2. The user selects the Contact Reporter option.
3. The system opens the internal contact function associated with the report.
4. The user writes and submits a message.
5. The system sends the message to the report creator.

### Acceptance Criteria

- Given an Active report created by another user, when the user selects Contact Reporter, then the system allows the user to send a message to the report creator.
- Given a report with Pending Review, Rejected, or Recovered status, when the user attempts to contact the report creator, then the system prevents the action.
- Given that the message is submitted successfully, when the system processes it, then the message is associated with the corresponding report.
- Given that the user is the report creator, when the user views the report, then the Contact Reporter option is not displayed.
- Given an empty message, when the user attempts to submit it, then the system prevents submission and displays a validation message.

### Postconditions

- A message associated with the report exists between the contacting user and the report creator.
- Personal contact information is not publicly exposed.
---

## FR09 — Access Administration Panel

**Description:** As an Administrator, I want to access the administration panel, so that I can perform moderation and management tasks.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user has the Administrator role.
- The administrator account is active.

### Main Flow

1. The Administrator logs in to the application.
2. The Administrator selects the administration panel.
3. The system verifies the user's role.
4. The system grants access to the administration functions.

### Acceptance Criteria

- Given an authenticated user with the Administrator role, when the user opens the administration panel, then the system grants access.
- Given an authenticated Regular User, when the user attempts to access the administration panel, then the system denies access.
- Given an inactive Administrator account, when the user attempts to access the administration panel, then the system denies access.
- Given successful access, when the panel loads, then the moderation and management options available to the Administrator are displayed.

### Postconditions

- The Administrator can access the authorized administration functions.
---

## FR10 — Moderate Reports

**Description:** As an Administrator, I want to review submitted reports, so that only appropriate reports become publicly visible.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Responsible** | To be assigned |

### Preconditions

- The Administrator is authenticated.
- At least one report with Pending Review status exists.

### Main Flow

1. The Administrator opens the moderation section.
2. The system displays reports with Pending Review status.
3. The Administrator selects a report.
4. The system displays the report information and attached image.
5. The Administrator reviews the report.
6. The Administrator approves or rejects the report.
7. The system updates the report status.
8. The system records the moderation action.

### Acceptance Criteria

- Given a report with Pending Review status, when the Administrator approves it, then the system changes its status to Active.
- Given a report with Pending Review status, when the Administrator rejects it, then the system changes its status to Rejected.
- Given an approved report, when a Regular User browses reports, then the report is publicly visible.
- Given a rejected report, when a Regular User browses or searches reports, then the report is not publicly visible.
- Given a moderation action, when the system updates the report, then the system records the responsible Administrator and the action timestamp.
- Given a user without the Administrator role, when the user attempts to moderate a report, then the system denies the action.

### Postconditions

- The report status is updated to Active or Rejected.
- The moderation action is traceable.
---

## FR11 — Edit Report

**Description:** As a user, I want to edit my own report, so that I can correct or update its information.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user is the creator of the report.
- The report exists in the system.
- The report has not been deleted.

### Main Flow

1. The user opens one of their reports.
2. The user selects the Edit option.
3. The system displays the current report information.
4. The user modifies one or more editable fields.
5. The user submits the changes.
6. The system validates the updated information.
7. The system saves the changes.
8. The system preserves the report's current status.

### Acceptance Criteria

- Given that the authenticated user is the report creator, when the user submits valid changes, then the system updates the report.
- Given that the authenticated user is not the report creator, when the user attempts to edit the report, then the system denies the action.
- Given one or more invalid or empty required fields, when the user submits the changes, then the system prevents the update and identifies the invalid fields.
- Given an Active report, when the creator edits it, then the report remains Active and does not return to Pending Review.
- Given a Pending Review report, when the creator edits it, then the report remains Pending Review.
- Given a Recovered report, when the creator edits its information, then the report remains Recovered.
- Given a Rejected report, when the creator attempts to edit it, then the system shall allow the edit only if rejected reports remain editable within the project scope.

### Postconditions

- The report contains the updated information.
- The report remains associated with its original creator.
- The report preserves its status unless another authorized action changes it.
---

## FR12 — Delete Report

**Description:** As a user, I want to delete my own report, so that it is no longer available when it is irrelevant or was created by mistake.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user is the creator of the report.
- The report exists in the system.

### Main Flow

1. The user opens one of their reports.
2. The user selects the Delete option.
3. The system displays a deletion confirmation message.
4. The user confirms the deletion.
5. The system removes the report from the user's available reports.
6. The system prevents the deleted report from appearing in public report lists and search results.

### Acceptance Criteria

- Given that the authenticated user is the report creator, when the user confirms the deletion, then the report is no longer available in the application.
- Given that the authenticated user is not the report creator, when the user attempts to delete the report, then the system denies the action.
- Given that the user cancels the confirmation, when the deletion dialog closes, then the report remains unchanged.
- Given a deleted report, when a user browses or searches reports, then the report is not displayed.
- Given a deleted report, when its creator opens their report history, then the system handles the report according to the defined data-retention policy.

### Postconditions

- The report is no longer publicly available.
- The report cannot be edited or contacted through normal user functions.
---

## FR13 — Mark Item as Recovered

**Description:** As a report creator, I want to mark an item as recovered, so that other users know that the search or return process has ended.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user is the creator of the report.
- The report has Active status.

### Main Flow

1. The user opens their Active report.
2. The user selects Mark as Recovered.
3. The system displays a confirmation message.
4. The user confirms the action.
5. The system changes the report status from Active to Recovered.
6. The system updates the report in public views.

### Acceptance Criteria

- Given an Active report owned by the authenticated user, when the user confirms the action, then the system changes the status to Recovered.
- Given a report that is not owned by the authenticated user, when the user attempts to mark it as recovered, then the system denies the action.
- Given a report with Pending Review or Rejected status, when the user attempts to mark it as recovered, then the system prevents the action.
- Given a Recovered report, when users browse or search reports, then the system clearly identifies the report as Recovered or excludes it according to the defined browsing rules.
- Given that the user cancels the confirmation, when the dialog closes, then the report remains Active.

### Postconditions

- The report status is Recovered.
- The report can no longer be contacted through the Contact Reporter function.
---

## FR14 — Manage Categories

**Description:** As an Administrator, I want to manage item categories, so that reports can be classified consistently.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user has the Administrator role.
- The administration panel is available.

### Main Flow

1. The Administrator opens the category management section.
2. The system displays the current categories.
3. The Administrator selects the option to create, edit, or remove a category.
4. The Administrator enters or modifies the category information.
5. The system validates the information.
6. The system saves the change.
7. The system updates the category list available in report forms.

### Acceptance Criteria

- Given a valid category name that does not already exist, when the Administrator creates it, then the category becomes available for report classification.
- Given an existing category, when the Administrator edits its name with valid information, then the system updates the category.
- Given a duplicate category name, when the Administrator attempts to create or rename a category, then the system rejects the action and displays a validation message.
- Given a category associated with existing reports, when the Administrator attempts to remove it, then the system shall apply the category deletion rule defined for the project.
- Given a Regular User, when the user attempts to access category management, then the system denies access.

### Postconditions

- The category list reflects the authorized change.
- Report creation and editing forms use the updated category list.

---

## FR15 — Email Notifications

**Description:** As a user, I want to receive email notifications about relevant activity on my reports, so that I can stay informed without continuously checking the application.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Responsible** | To be assigned |

### Preconditions

- The user has an active registered account.
- The user's institutional email address is available.
- A notification-triggering event occurs.

### Main Flow

1. A relevant event occurs in the application.
2. The system identifies the affected user.
3. The system prepares an email notification containing the relevant event information.
4. The system sends the notification to the user's institutional email address.
5. The system records the notification result.

### Acceptance Criteria

- Given that another user contacts the creator of an Active report, when the message is submitted, then the system sends an email notification to the report creator.
- Given that an Administrator approves a report, when the report status changes to Active, then the system sends an email notification to the report creator.
- Given that an Administrator rejects a report, when the report status changes to Rejected, then the system sends an email notification to the report creator.
- Given a failure while sending an email, when the failure occurs, then the system records the error without reversing the main application action.
- Given a notification-triggering event, when the system sends the email, then the message is addressed to the institutional email associated with the affected account.

### Postconditions

- The affected user receives an email notification when delivery succeeds.
- The notification result is recorded by the system.
---

## FR16 — Report History

**Description:** As a Regular User, I want to view the reports I have previously created, so that I can review their information and current status.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user has access to the My Reports section.

### Main Flow

1. The user opens the My Reports section.
2. The system identifies the authenticated user.
3. The system retrieves the reports created by that user.
4. The system displays each report with its summary information and current status.
5. The user selects a report to view its complete information.

### Acceptance Criteria

- Given an authenticated user who has created reports, when the user opens the My Reports section, then the system displays all reports associated with that user.
- Given reports with different statuses, when the report history is displayed, then the system shows the current status of each report.
- Given a user who has not created any reports, when the user opens the My Reports section, then the system displays an informative empty state.
- Given an authenticated user, when the report history is displayed, then the system does not include reports created by other users.
- Given a report with Pending Review, Active, Recovered, or Rejected status, when its creator opens the report history, then the report is displayed with the corresponding status.

### Postconditions

- The user can view the reports associated with their account.
- No report information is modified by viewing the report history.
---

## FR17 — Report Submission Confirmation

**Description:** As a user submitting a report, I want to receive confirmation that the report was successfully created, so that I know it was received by the system and sent for administrative review.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user has completed a lost or found item report form.
- The submitted report information satisfies the required validations.

### Main Flow

1. The user submits the completed report form.
2. The system validates the report information.
3. The system creates the report with Pending Review status.
4. The system displays a submission confirmation message.
5. The confirmation informs the user that the report is awaiting administrative review.

### Acceptance Criteria

- Given a valid lost item report, when the user submits it successfully, then the system displays a confirmation message.
- Given a valid found item report, when the user submits it successfully, then the system displays a confirmation message.
- Given a successfully submitted report, when the confirmation is displayed, then it indicates that the report has Pending Review status.
- Given invalid or incomplete report information, when the user attempts to submit the form, then the system does not display a success confirmation.
- Given an error that prevents the report from being stored, when the submission fails, then the system displays an error message instead of a success confirmation.

### Postconditions

- A successfully submitted report exists with Pending Review status.
- The user is informed that the report was received and is awaiting moderation.

---

## FR18 — View Report Details

**Description:** As a user, I want to view the complete information of an available report, so that I can determine whether the reported item is relevant to me.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The selected report exists.
- The user is authorized to view the selected report.

### Main Flow

1. The user selects a report from a report list, search result, or report history.
2. The system retrieves the complete information associated with the report.
3. The system displays the report title.
4. The system displays the item description and category.
5. The system displays the report type, date, and location.
6. The system displays the attached image.
7. The system displays the current report status.
8. The system displays the actions available to the user according to their role and relationship with the report.

### Acceptance Criteria

- Given an Active report selected from the public report list, when the user opens it, then the system displays its complete information.
- Given a report selected by its creator from the My Reports section, when the creator opens it, then the system displays its complete information and current status.
- Given a report with an attached image, when the report details are displayed, then the corresponding image is shown.
- Given a report without an available image, when the report details are displayed, then the remaining report information is still shown.
- Given a report that does not exist or is unavailable to the user, when the user attempts to open it, then the system displays an informative message.
- Given an Active report created by another user, when its details are displayed, then the Contact Reporter action is available.
- Given a report owned by the authenticated user, when its details are displayed, then the actions authorized for the creator are available.

### Postconditions

- The user can view the complete information of the selected report.
- No report information is modified by viewing its details.
---

## FR19 — Manage User Accounts

**Description:** As an Administrator, I want to manage registered Regular User accounts, so that access to BackToYou can be controlled when necessary.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 3 |
| **Responsible** | To be assigned |

### Preconditions

- The Administrator is authenticated.
- The Administrator has access to the user management section.
- At least one Regular User account exists in the system.

### Main Flow

1. The Administrator opens the user management section.
2. The system displays the registered Regular User accounts.
3. The Administrator searches for or selects a user account.
4. The system displays the account information and current status.
5. The Administrator activates or deactivates the selected account.
6. The system requests confirmation of the account status change.
7. The Administrator confirms the action.
8. The system updates the account status.
9. The system records the administrative action.

### Acceptance Criteria

- Given an active Regular User account, when the Administrator confirms its deactivation, then the system changes the account status to inactive.
- Given an inactive Regular User account, when the Administrator confirms its activation, then the system changes the account status to active.
- Given an inactive account, when the user attempts to log in, then the system denies access.
- Given a reactivated account and valid credentials, when the user logs in, then the system grants access to the Regular User functions.
- Given a Regular User, when the user attempts to access the user management section, then the system denies access.
- Given an administrative account status change, when the system completes the action, then it records the responsible Administrator and timestamp.
- Given that the Administrator cancels the confirmation, when the dialog closes, then the user account remains unchanged.

### Postconditions

- The selected Regular User account reflects the updated status.
- The account management action is traceable.
---

## FR20 — Manage Administrator Accounts

**Description:** As an authorized Administrator, I want to grant or revoke Administrator privileges, so that administrative responsibilities can be assigned securely.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 3 |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated as an Administrator.
- The Administrator is authorized to manage Administrator privileges.
- The account being managed exists in the system.

### Main Flow

1. The authorized Administrator opens the administrator management section.
2. The system displays the accounts and their assigned roles.
3. The Administrator selects an account.
4. The Administrator selects the option to grant or revoke Administrator privileges.
5. The system requests confirmation.
6. The Administrator confirms the role change.
7. The system validates that the action does not leave the application without an active Administrator.
8. The system updates the selected account's role.
9. The system records the role management action.

### Acceptance Criteria

- Given an eligible Regular User account, when an authorized Administrator grants Administrator privileges, then the system assigns the Administrator role to that account.
- Given an Administrator account, when an authorized Administrator revokes its privileges, then the system changes the account to the Regular User role.
- Given the last active Administrator account, when an attempt is made to revoke its Administrator privileges, then the system prevents the action.
- Given an Administrator who is not authorized to manage Administrator privileges, when the user attempts to change another account's role, then the system denies the action.
- Given a Regular User, when the user attempts to access the administrator management section, then the system denies access.
- Given a successful role change, when the system completes the action, then it records the responsible Administrator and timestamp.
- Given that the Administrator cancels the confirmation, when the dialog closes, then the selected account's role remains unchanged.

### Postconditions

- The selected account reflects the assigned role.
- At least one active Administrator remains in the application.
- The role management action is traceable.

## Additional Requirements in the Backlog (Not Included in the Top 20 Prioritized Requirements)

The following requirements remain in the GitHub Backlog for future sprints but are **not** included in the 20 prioritized requirements for this delivery.

---

## FR21 — Dashboard Statistics

**Description:** As an Administrator, I want to view a summary of key report and user figures on the administration overview, so that I can quickly understand the current state of BackToYou and identify pending work.

| Attribute | Value |
|-----------|-------|
| **Priority** | Won't (for now) |
| **Sprint** | Backlog |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated as an Administrator.
- The Administrator has access to the administration section.

### Main Flow

1. The Administrator opens the administration overview.
2. The system calculates the number of reports in each status: Pending Review, Active, Recovered, and Rejected.
3. The system calculates the number of Lost and Found reports.
4. The system calculates the number of registered Regular User accounts.
5. The system displays each figure as a summary indicator.
6. The Administrator selects an indicator.
7. The system displays the list of records that correspond to the selected indicator.

### Acceptance Criteria

- Given existing reports in different statuses, when the Administrator opens the administration overview, then the system displays the correct number of reports for each status.
- Given a report whose status changes, when the Administrator reloads the overview, then the figures reflect the updated status.
- Given no reports in a specific status, when the overview is displayed, then the system shows zero for that indicator.
- Given the Pending Review indicator, when the Administrator selects it, then the system displays the list of reports pending review.
- Given a Regular User, when the user attempts to access the administration overview, then the system denies access.

### Postconditions

- The Administrator can view up-to-date summary figures.
- No report or account information is modified by viewing the statistics.

---

## FR22 — AI-Based Object Description

**Description:** As a user, I want the system to suggest a description of my item based on its uploaded image, so that I can create a complete and accurate report with less effort.

| Attribute | Value |
|-----------|-------|
| **Priority** | Won't (for now) |
| **Sprint** | Backlog |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user is creating or editing a Lost or Found report.
- The user has selected the AI-assisted description method (FR23).
- The user has uploaded a valid image of the item.

### Main Flow

1. The user uploads an image of the item.
2. The user requests an AI-generated description.
3. The system sends the image to the AI description service.
4. The system receives a suggested title, description, and category.
5. The system fills the corresponding report fields with the suggestions.
6. The system indicates that the fields were generated automatically.
7. The user reviews, edits, or discards the suggestions.
8. The user submits the report.

### Acceptance Criteria

- Given a valid item image, when the user requests an AI-generated description, then the system fills the title, description, and category fields with suggested values.
- Given AI-generated suggestions, when they are displayed, then the user can edit or discard every suggested field before submitting.
- Given AI-generated suggestions, when the user has not submitted the form, then the system does not create the report automatically.
- Given a suggested category that does not exist in the system, when the suggestions are applied, then the category field is left for the user to select.
- Given that the AI service is unavailable or returns an error, when the user requests a description, then the system displays an informative message and allows the user to complete the fields manually.
- Given an image that does not clearly show an item, when the AI service cannot produce a description, then the system informs the user and keeps the form editable.

### Postconditions

- The report form contains AI-suggested information reviewed by the user.
- The report is created only after the user confirms and submits it.
- The report follows the standard moderation workflow (Pending Review).

---

## FR23 — Description Method Selection

**Description:** As a user, I want to choose whether to describe my item manually or with AI assistance, so that I can create my report in the way that is most convenient for me.

| Attribute | Value |
|-----------|-------|
| **Priority** | Won't (for now) |
| **Sprint** | Backlog |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated.
- The user has started creating a Lost or Found report.

### Main Flow

1. The user opens the report creation form.
2. The system displays the available description methods: Manual and AI-assisted.
3. The user selects a description method.
4. If the user selects Manual, the system displays the standard empty report fields.
5. If the user selects AI-assisted, the system requests an item image and starts the flow described in FR22.
6. The user can change the selected method before submitting the report.
7. The user completes and submits the report.

### Acceptance Criteria

- Given the report creation form, when it is opened, then the system displays the Manual and AI-assisted options.
- Given that the user selects Manual, when the form is displayed, then the user can complete all fields without using AI.
- Given that the user selects AI-assisted, when the form is displayed, then the system requests an item image before generating suggestions.
- Given that the AI-assisted method is unavailable, when the form is opened, then the system disables that option and allows the user to continue with the Manual method.
- Given that the user switches from AI-assisted to Manual, when the change is made, then the information already entered in the form is kept.

### Postconditions

- The report is created with the description method selected by the user.
- The user can always complete a report manually.

---

## FR24 — Recent Reports Feed

**Description:** As a user, I want to see the most recently published reports on the home page, so that I can quickly identify items that may be relevant to me.

| Attribute | Value |
|-----------|-------|
| **Priority** | Won't (for now) |
| **Sprint** | Backlog |
| **Responsible** | To be assigned |

### Preconditions

- The user is on the BackToYou home page.
- At least one report has been approved by an Administrator.

### Main Flow

1. The user opens the home page.
2. The system retrieves the most recent Active reports.
3. The system orders the reports from newest to oldest.
4. The system displays a limited number of reports in the feed.
5. For each report, the system displays the title, report type, category, location, date, and image.
6. The user selects a report from the feed.
7. The system displays the report details (FR18).

### Acceptance Criteria

- Given several Active reports, when the home page is opened, then the system displays them ordered from newest to oldest.
- Given reports in Pending Review, Rejected, or Recovered status, when the feed is displayed, then those reports are not included.
- Given more Active reports than the feed limit, when the feed is displayed, then only the most recent reports up to the limit are shown, with an option to view all reports.
- Given no Active reports, when the home page is opened, then the system displays an informative message instead of the feed.
- Given a report in the feed, when the user selects it, then the system opens its report details.
- Given a report without an available image, when it is displayed in the feed, then the system shows a placeholder and the remaining information.

### Postconditions

- The user can view and access the most recent Active reports.
- No report information is modified by viewing the feed.

---

## FR25 — Lost Item Statistics Dashboard

**Description:** As an Administrator, I want to analyze lost and found item statistics by category, location, and period, so that I can identify recurring patterns and support decisions to reduce item loss on campus.

| Attribute | Value |
|-----------|-------|
| **Priority** | Won't (for now) |
| **Sprint** | Backlog |
| **Responsible** | To be assigned |

### Preconditions

- The user is authenticated as an Administrator.
- The Administrator has access to the administration section.
- Reports exist in the system.

### Main Flow

1. The Administrator opens the statistics dashboard.
2. The system displays the number of Lost and Found reports for the default period.
3. The system displays the distribution of reports by category.
4. The system displays the locations with the highest number of reports.
5. The system displays the recovery rate (Recovered reports compared with approved reports).
6. The system displays the evolution of reports over time.
7. The Administrator filters the statistics by date range, report type, or category.
8. The system updates all indicators and charts according to the selected filters.

### Acceptance Criteria

- Given existing reports, when the Administrator opens the dashboard, then the system displays statistics by category, location, and period.
- Given a selected date range, when the filter is applied, then all indicators and charts include only the reports within that range.
- Given a selected category or report type, when the filter is applied, then the statistics are updated accordingly.
- Given approved and recovered reports, when the recovery rate is displayed, then it is calculated from the reports included in the current filters.
- Given filters that match no reports, when they are applied, then the system displays an informative message instead of empty charts.
- Given Rejected reports, when statistics are calculated, then they are excluded from the recovery rate.
- Given a Regular User, when the user attempts to access the statistics dashboard, then the system denies access.

### Postconditions

- The Administrator can view statistics based on the selected filters.
- No report information is modified by viewing the statistics.

---

## FR26 — Report Review Notification

**Description:** As a user, I want to be notified when an Administrator approves or rejects my report, so that I know whether my report is public or needs to be corrected.

| Attribute | Value |
|-----------|-------|
| **Priority** | Won't (for now) |
| **Sprint** | Backlog |
| **Responsible** | To be assigned |

### Preconditions

- The user has created a report.
- The report is in Pending Review status.
- An Administrator has reviewed the report.

### Main Flow

1. The Administrator approves or rejects the report.
2. The system updates the report status to Active or Rejected.
3. The system generates a notification for the report creator.
4. The notification includes the report title, the review result, and the review date.
5. If the report was rejected, the notification includes the reason provided by the Administrator.
6. The system sends the notification by email to the creator's institutional address.
7. The system displays the notification in the creator's My Reports section.
8. The user opens the notification and accesses the report details.

### Acceptance Criteria

- Given a report in Pending Review, when an Administrator approves it, then the creator receives a notification indicating that the report is now public.
- Given a report in Pending Review, when an Administrator rejects it, then the creator receives a notification that includes the rejection reason.
- Given a sent notification, when the user opens it, then the system displays the related report details.
- Given that the email cannot be delivered, when the review is completed, then the review result is still saved and the notification remains visible in My Reports.
- Given a notification about a report, when another user attempts to view it, then the system denies access.
- Given a report that was already reviewed, when no status change occurs, then the system does not send a duplicate notification.

### Postconditions

- The report creator is informed of the review result.
- The report status reflects the Administrator's decision.
- The notification is associated with the corresponding report.

---

## NFR27 — Layout and Page Centering

**Description:** As a user, I want every page of BackToYou to be centered and consistently organized on any screen size, so that the application looks orderly and is comfortable to use on a computer or a phone.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 3 |
| **Responsible** | To be assigned |

### Preconditions

- All pages extend the shared base template.
- The brand manual defines the layout grid and breakpoints.

### Main Flow

1. The system places the content of every page inside a centered main container with a maximum width of 1120 px.
2. The system applies consistent side margins: 32 px on desktop and 16 px on mobile.
3. The system aligns the header, the main content, and the footer to the same container edges.
4. The system organizes the home page in this order: header, hero, recent reports, and footer.
5. The system displays report cards in a grid of 4 columns on desktop, 2 columns on tablet, and 1 column on mobile.
6. The system applies a consistent spacing scale (multiples of 4 px) between elements and sections.

### Acceptance Criteria

- Given a screen wider than 1120 px, when any page is displayed, then its content is horizontally centered with equal empty space on both sides.
- Given any page, when it is displayed, then the header, content, and footer start and end at the same horizontal edges.
- Given a screen width of 360 px, when any page is displayed, then there is no horizontal scrolling and all content remains visible.
- Given the report list, when it is displayed on desktop, tablet, or mobile, then the cards use 4, 2, or 1 columns respectively.
- Given cards in the same row, when they are displayed, then they share the same height, padding, and alignment.
- Given forms and detail pages, when they are displayed, then they are centered and do not exceed a readable width.

### Postconditions

- All pages share the same centered container, margins, and grid.
- The application is usable on computers, tablets, and phones.

---

## NFR28 — Brand Color Palette

**Description:** As a user, I want BackToYou to use a consistent and calm color palette, so that the application feels trustworthy, easy to read, and recognizable as a single product.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 3 |
| **Responsible** | To be assigned |

### Preconditions

- The brand manual defines the approved palette: **Salvia** (base) and **Ciruela** (accent).
- The application uses shared style variables (design tokens) instead of hard-coded colors.

### Main Flow

1. The development team defines the palette as design tokens in the global stylesheet.
2. The system applies the **Salvia** base tones to text, backgrounds, surfaces, borders, and primary actions.
3. The system applies the **Ciruela** accent tones only to the approved accent elements.
4. The system applies the defined color and shape combination to each report status.
5. The team verifies the contrast of every text and background combination.

**Base palette — Salvia**

| Token | Hex | Use |
|-------|-----|-----|
| Salvia 900 | `#1C2621` | Main text and headings |
| Salvia 800 | `#2B3B33` | Primary buttons, header, *Lost* status |
| Salvia 700 | `#3F564A` | Icons and strong secondary elements |
| Salvia 500 | `#647C6E` | Secondary text, metadata, *Pending* status text |
| Salvia 300 | `#A3B5A9` | Strong borders, chart bars, dashed outlines |
| Salvia 200 | `#CDD9D0` | Borders, dividers, *Recovered* status background |
| Salvia 100 | `#E6EDE8` | Secondary sections and surfaces |
| Salvia 50 | `#F5F8F5` | Page background |

**Accent palette — Ciruela**

| Token | Hex | Use |
|-------|-----|-----|
| Ciruela light | `#EDE7EE` | Secondary button background, soft highlights |
| Ciruela soft | `#D8CEDA` | *Found* status background |
| Ciruela medium | `#B2A3B6` | Accent on dark backgrounds |
| Ciruela strong | `#56425C` | Logo, highlighted phrase, links, highlighted chart value, *Found* status text |

### Acceptance Criteria

- Given any page of the application, when it is displayed, then all colors correspond to the approved Salvia and Ciruela tokens.
- Given the Ciruela accent, when it is used, then it appears only in the logo, the highlighted phrase of the hero, the *Found* status, the highlighted chart value, and links.
- Given a report status, when it is displayed, then it follows the defined combination: *Lost* (solid Salvia 800 with Salvia 50 text), *Found* (Ciruela soft with Ciruela strong text), *Recovered* (Salvia 200 with Salvia 800 text), and *Pending Review* (dashed Salvia 300 border with Salvia 500 text).
- Given any text over a background, when its contrast is measured, then it meets WCAG AA (at least 4.5:1 for normal text and 3:1 for large text).
- Given a report status, when it is displayed, then it can be identified by its label and shape, not only by its color.
- Given a new component, when it is styled, then it uses the palette tokens and not new hexadecimal values.

### Postconditions

- The application uses a single, documented color palette.
- The palette is defined in one place and can be updated globally.

---

## NFR29 — Typography

**Description:** As a user, I want the text of BackToYou to follow a clear typographic hierarchy, so that I can quickly identify titles, content, and secondary information.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 3 |
| **Responsible** | To be assigned |

### Preconditions

- The brand manual defines the approved typefaces.
- The typefaces are available through Google Fonts under a free license.

### Main Flow

1. The development team loads the approved typefaces in the base template.
2. The system applies **DM Serif Display** to the main headings and the wordmark.
3. The system applies **DM Sans** to body text, navigation, forms, buttons, and data.
4. The system applies the defined type scale to each text level.
5. The system defines fallback fonts in case the typefaces cannot be loaded.

| Level | Typeface | Size (desktop / mobile) | Weight |
|-------|----------|-------------------------|--------|
| Hero heading | DM Serif Display | 64 px / 36 px | Regular |
| Page title (H1) | DM Serif Display | 40 px / 30 px | Regular |
| Section title (H2) | DM Serif Display | 28 px / 22 px | Regular |
| Card title (H3) | DM Sans | 16 px | Bold |
| Body text | DM Sans | 16 px | Regular |
| Secondary text and metadata | DM Sans | 13 px | Regular |
| Labels, navigation, and status badges | DM Sans (uppercase, letter-spaced) | 11–12 px | Medium / Bold |

### Acceptance Criteria

- Given any page, when it is displayed, then headings use DM Serif Display and the remaining text uses DM Sans.
- Given the type scale, when text is rendered, then each level uses its defined size and weight.
- Given a mobile screen, when a page is displayed, then headings use the mobile sizes and no text overflows its container.
- Given that the typefaces cannot be loaded, when a page is displayed, then the system uses the defined fallback fonts and remains readable.
- Given body text, when it is displayed, then lines do not exceed approximately 75 characters in width.
- Given a text hierarchy, when elements are distinguished, then the difference is made by size, weight, or spacing and not only by color.

### Postconditions

- All pages share the same typefaces and type scale.

---

## NFR30 — Brand Logo

**Description:** As a user, I want BackToYou to have a recognizable logo, so that I can identify the application in the interface and in the browser tab.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 3 |
| **Responsible** | To be assigned |

### Preconditions

- The team has selected the final logo from the proposed concepts.
- The logo follows the approved palette (NFR28) and typography (NFR29).

### Main Flow

1. The team selects the final **BTY** monogram and the **BackToYou** wordmark.
2. The team exports the logo in SVG format in its versions: monogram, horizontal lockup (monogram + wordmark), light background, and dark background.
3. The system displays the horizontal lockup in the header of every page.
4. The system uses the monogram as the browser favicon.
5. The logo links to the home page.
6. The brand manual documents the logo versions, clear space, minimum sizes, and incorrect uses.

### Acceptance Criteria

- Given any page, when it is displayed, then the header shows the BackToYou logo and selecting it opens the home page.
- Given the browser tab, when the application is open, then the BTY monogram is displayed as the favicon.
- Given the favicon at 16 px and 32 px, when it is displayed, then the monogram remains recognizable.
- Given a light or dark background, when the logo is displayed, then the corresponding version is used and remains legible.
- Given the logo, when it is displayed, then it uses only colors from the approved palette.
- Given the logo, when it is rendered, then it is not distorted, rotated, or recolored outside the approved versions.
- Given the logo image, when a screen reader reads it, then it provides the alternative text "BackToYou".

### Postconditions

- The application displays a single official logo.
- The logo files and usage rules are available in the brand manual.

---

## NFR31 — Consistent User Experience

**Description:** As a user, I want every section of BackToYou to work in the same way, so that I can learn the application once and use any part of it without confusion.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 3 |
| **Responsible** | To be assigned |

### Preconditions

- All pages extend the shared base template.
- The layout (NFR27), palette (NFR28), and typography (NFR29) are defined.

### Main Flow

1. The system displays the same navigation bar on every page, with the current section highlighted.
2. The system uses the same terms for the same concepts throughout the application: *Lost*, *Found*, *Pending Review*, *Active*, *Recovered*, and *Rejected*.
3. The system displays all interface text in the same language.
4. After every action (create, edit, delete, approve, reject, contact), the system displays a success or error message in the same position and format.
5. Before every destructive or irreversible action, the system requests confirmation using the same confirmation pattern.
6. When a list has no results, the system displays an empty state that explains the situation and suggests the next action.
7. When a page is not found or access is denied, the system displays a friendly error page with a way back to the application.

### Acceptance Criteria

- Given any page, when it is displayed, then the navigation bar shows the same options for the same user role and highlights the current section.
- Given a report status, when it is displayed on any page, then it uses the same name and the same visual label.
- Given any page, when it is displayed, then all interface text is written in the same language.
- Given a completed action, when the page is updated, then a message confirms the result in the same position used by the rest of the application.
- Given a destructive action such as deleting a report or deactivating an account, when the user selects it, then the system asks for confirmation before executing it.
- Given a list without results, when it is displayed, then the system shows an empty state with guidance instead of a blank area.
- Given a page that does not exist or is not authorized, when the user opens it, then the system displays a friendly error page with a link to the home page.
- Given any form, when it is displayed, then labels, required fields, error messages, and buttons follow the same structure and placement.

### Postconditions

- Users can predict how each section works based on the rest of the application.
- Terminology, feedback, and navigation are consistent across all pages.

---

## NFR32 — UI Components and Interaction States

**Description:** As a user, I want buttons, cards, forms, and status labels to look and behave the same across the application, so that I can recognize them and understand how to interact with them.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 3 |
| **Responsible** | To be assigned |

### Preconditions

- The layout (NFR27), palette (NFR28), and typography (NFR29) are defined.
- The base template and global stylesheet are shared by all pages.

### Main Flow

1. The development team defines reusable styles for buttons, links, cards, form fields, status badges, navigation, and messages.
2. The system displays the **primary button** in solid Salvia 800 with light text for the main action of each page.
3. The system displays the **secondary button** in Ciruela light with Ciruela strong text.
4. The system displays **text links** in Ciruela strong.
5. The system displays **cards** on a light surface with a thin Salvia 200 border and rounded corners.
6. The system applies subtle hover, focus, and disabled states to every interactive element.
7. The system displays success and error messages with the palette tones and a clear text explanation.

### Acceptance Criteria

- Given any page, when it has a main action, then that action uses the primary button style.
- Given buttons of the same type, when they are displayed on different pages, then they share the same color, size, corner radius, and typography.
- Given an interactive element, when the user hovers over it, then it shows a subtle tonal change.
- Given an interactive element, when it receives keyboard focus, then it shows a visible focus indicator.
- Given a disabled button, when it is displayed, then it looks inactive and cannot be activated.
- Given a form field with an error, when the form is validated, then the field is highlighted and an explanatory message appears next to it.
- Given a user who prefers reduced motion, when animations would run, then they are disabled or minimized.

### Postconditions

- Components look and behave consistently throughout the application.
- New pages can be built reusing the defined components.

---

## NFR33 — Application Performance

**Description:** As a user, I want BackToYou to load pages and respond to my actions quickly, so that I can report and find items without long waits.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 4 |
| **Responsible** | To be assigned |

### Preconditions

- The application is running with realistic data (at least 200 reports with images).
- The user has a standard internet connection.

### Main Flow

1. The user opens a page of the application.
2. The system retrieves only the data required for that page, avoiding repeated database queries per report.
3. The system displays report lists in pages of a limited number of reports.
4. The system stores uploaded images in a reduced size suitable for the web and displays smaller versions in lists.
5. The system serves static files (styles, fonts, and icons) so that the browser can cache them.
6. When an operation may take longer (such as the AI description in FR22), the system displays a loading indicator and applies a maximum waiting time.

### Acceptance Criteria

- Given the home page and the report list, when they are opened with 200 or more reports, then they are fully displayed in less than 2 seconds.
- Given the report list, when it contains more reports than the page limit, then the system displays them in pages with navigation between pages.
- Given a report list, when it is loaded, then the number of database queries does not grow with the number of reports displayed.
- Given an uploaded image larger than the defined dimensions, when the report is saved, then the system stores a reduced version without visible loss of quality.
- Given a form submission, when it is completed, then the system responds in less than 2 seconds, excluding external services.
- Given an operation that depends on an external service, when it exceeds its maximum waiting time, then the system stops waiting and displays an informative message.
- Given a user who visits several pages, when static files have already been loaded, then the browser reuses them instead of downloading them again.

### Postconditions

- Users can navigate and complete actions without noticeable delays.
- The application keeps its response times as the number of reports grows.

---

## 2.2 Usability Requirements

Usability requirements define measurable criteria related to the effectiveness, efficiency, accessibility, and consistency of the BackToYou user experience.

| ID | Usability Requirement |
|----|-----------------------|
| **UR01** | A first-time user shall be able to complete the registration process in three steps or fewer and within two minutes, without external assistance. |
| **UR02** | The system shall return search results within three seconds for at least 95% of search requests under normal operating conditions. |
| **UR03** | A first-time user shall be able to create a lost or found item report, including an image, within five minutes and without external guidance. |
| **UR04** | The user interface shall remain legible and fully functional on devices with screen widths between 360 pixels and 1920 pixels. |
| **UR05** | At least 90% of users participating in a usability test shall correctly identify whether a report has Pending Review, Active, Recovered, or Rejected status without additional explanation. |
| **UR06** | The visual identity of the application, including colors, typography, terminology, and logo usage, shall remain consistent with EAFIT's institutional branding guidelines across all application pages, as verified through a design compliance checklist. |

---

## 2.3 Logical Database Requirements

Logical database requirements define the information that BackToYou must store, the relationships between its data entities, the integrity constraints that must be enforced, and the required data-retention conditions.

| ID | Logical Database Requirement |
|----|------------------------------|
| **DR01** | The system shall store a record for each user containing the user's full name, institutional email address, assigned role, account status, password hash, and registration date. |
| **DR02** | The system shall store a record for each item report containing its type, title, description, category, event date, location, status, creation date, reporting user reference, and associated image references. |
| **DR03** | The system shall store image attachment records associated with their corresponding item reports and shall allow each image to be retrieved through its report reference. |
| **DR04** | The system shall enforce referential integrity so that every item report is associated with an existing registered user and no report can exist without a valid reporting user reference. |
| **DR05** | The system shall retain report records for at least six months after the report status changes to Recovered to support report history and auditing. |
| **DR06** | The system shall store a record of every report moderation action, including the action type, the affected report, the Administrator responsible for the action, and the date and time when the action occurred. |

--

# 3. Video: https://youtube.com/shorts/5a6KuVR2oSk?si=5mBWBiR6h1VZ00LX 

# 4. Project Management

## 4.1 GitHub Project

The BackToYou project tasks and requirements are managed through GitHub Projects.

The following Must requirements were assigned to Sprint 1:

- FR01 — User Registration
- FR02 — User Login
- FR03 — Create Lost Item Report
- FR04 — Create Found Item Report
- FR05 — Upload Item Image
- FR06 — Browse Reports
- FR07 — Search Items
- FR08 — Contact Reporter
- FR09 — Access Administration Panel
- FR10 — Moderate Reports

**GitHub Project link:** To be added

## 4.2 Weekly Meetings

Weekly meeting records will be added after confirming the required format with the course instructor.

## 4.3 Sprint Retrospective

The Sprint 1 retrospective will be documented after completing the sprint and confirming the required format with the course instructor.

## 4.4 Class Activities

Class activities related to the project will be documented in this section as they are assigned.
---

## Weekly Meetings

Each team member should answer:

1. What did you do last week?
2. What are you going to do this week?
3. Are there any obstacles?
<img width="1600" height="915" alt="image" src="https://github.com/user-attachments/assets/11a9935f-5a29-466f-9c4f-0ed66770bbac" />
<img width="1600" height="902" alt="image" src="https://github.com/user-attachments/assets/5efef713-e0c3-4bbf-8ed8-b1b6d5b2314c" />

---

## Sprint Retrospective

The team should answer:

### Continue Doing

Best practices that should continue.

### Start Doing

Process improvements that should be introduced.

### Stop Doing

Practices, bottlenecks, or problems that should be eliminated.