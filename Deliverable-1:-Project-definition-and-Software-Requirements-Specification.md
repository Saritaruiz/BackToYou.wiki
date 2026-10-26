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
- **NFR:** Non-Functional Requirement (design, usability, and performance)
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

The first 20 requirements (FR01–FR20) are the prioritized scope of the project. FR21–FR25 were added to the backlog and delivered in Sprint 3. FR26 and FR39–FR45 belong to Sprint 4; FR39 and FR43 are already delivered. FR27–FR38 are not used because those numbers belong to the non-functional requirements (NFR27–NFR38).

| ID | Functional Requirement | Priority | Sprint | Status | Responsible |
|----|------------------------|----------|--------|--------|-------------|
| FR01 | User Registration | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR02 | User Login | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR03 | Create Lost Item Report | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR04 | Create Found Item Report | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR05 | Upload Item Image | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR06 | Browse Reports | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR07 | Search Items | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR08 | Contact Reporter | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR09 | Access Administration Panel | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR10 | Moderate Reports | Must | Sprint 1 | Done | Isabel Acevedo Acosta |
| FR11 | Edit Report | Should | Sprint 2 | Done | Sara Ruiz |
| FR12 | Delete Report | Should | Sprint 2 | Done | Sara Ruiz |
| FR13 | Mark Item as Recovered | Should | Sprint 2 | Done | Sara Ruiz |
| FR14 | Manage Categories | Should | Sprint 2 | Done | Isabel Acevedo Acosta |
| FR15 | Email Notifications | Should | Sprint 2 | Done | Isabel Acevedo Acosta |
| FR16 | Report History | Should | Sprint 2 | Done | Sara Ruiz |
| FR17 | Report Submission Confirmation | Should | Sprint 2 | Done | Isabel Acevedo Acosta |
| FR18 | View Report Details | Should | Sprint 2 | Done | Sara Ruiz |
| FR19 | Manage User Accounts | Could | Sprint 3 | Done | Sara Ruiz |
| FR20 | Manage Administrator Accounts | Could | Sprint 3 | Done | Sara Ruiz |
| FR21 | Edit and Remove Pending Reports | Could | Sprint 3 | Done | Sara Ruiz |
| FR22 | AI-Based Object Description | Could | Sprint 3 | Done | Sara Ruiz |
| FR23 | Description Method Selection | Could | Sprint 3 | Done | Isabel Acevedo Acosta |
| FR24 | Recent Reports Feed | Could | Sprint 3 | Done | Isabel Acevedo Acosta |
| FR25 | Lost Item Statistics Dashboard | Could | Sprint 3 | Done | Isabel Acevedo Acosta |
| FR26 | In-App Report Review Notification | Won't for now | Sprint 4 | Pending | Isabel Acevedo Acosta |
| FR39 | Password Recovery and Change | Must | Sprint 4 | Done | Sara Ruiz |
| FR40 | Reply to Contact Messages | Should | Sprint 4 | Pending | Isabel Acevedo Acosta |
| FR41 | Lost and Found Match Suggestions | Should | Sprint 4 | Pending | Isabel Acevedo Acosta |
| FR42 | Advanced Search Filters and Sorting | Should | Sprint 4 | Pending | Isabel Acevedo Acosta |
| FR43 | Flag Inappropriate Reports | Could | Sprint 4 | Done | Sara Ruiz |
| FR44 | Moderation Activity Log | Could | Sprint 4 | In progress | Sara Ruiz |
| FR45 | Report Expiration and Renewal | Could | Sprint 4 | Pending | Isabel Acevedo Acosta |

> **Note on FR21:** FR21 was originally listed as *Dashboard Statistics*. During Sprint 3 it was redefined as the administrator's ability to edit and remove reports while they are pending review, which is what the application implements. The statistics view is covered by FR25.
>
> **Note on FR26:** email notifications for approved and rejected reports were delivered in Sprint 2 as part of FR15. FR26 now covers only what is still pending: an in-app notification and a rejection reason written by the administrator.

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

#### Sprint 3 — Administration, AI Assistance, and Brand Foundations

- FR19 — Manage User Accounts
- FR20 — Manage Administrator Accounts
- FR21 — Edit and Remove Pending Reports
- FR22 — AI-Based Object Description
- FR23 — Description Method Selection
- FR24 — Recent Reports Feed
- FR25 — Lost Item Statistics Dashboard
- NFR27 — Layout and Page Centering
- NFR28 — Brand Color Palette
- NFR34 — Security and Privacy
- NFR35 — Automated Testing (applied from Sprint 1 to Sprint 3)

#### Sprint 4 — Brand Identity, Communication, and Final Features

- FR26 — In-App Report Review Notification
- FR39 — Password Recovery and Change (Done)
- FR40 — Reply to Contact Messages
- FR41 — Lost and Found Match Suggestions
- FR42 — Advanced Search Filters and Sorting
- FR43 — Flag Inappropriate Reports (Done)
- FR44 — Moderation Activity Log (In progress)
- FR45 — Report Expiration and Renewal
- NFR29 — Typography (Done)
- NFR30 — Brand Logo (Done)
- NFR31 — Consistent User Experience (Done)
- NFR32 — UI Components and Interaction States (Done)
- NFR33 — Application Performance (In progress)
- NFR36 — Motion and Animations (Done)
- NFR37 — Category Iconography (Done)
- NFR38 — Editorial Page Design (Done)

---

### Functional Requirements Specification

Each functional requirement includes:

- Description
- Priority
- Assigned sprint
- Status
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
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user has an institutional email address ending in `@eafit.edu.co`.
- The institutional email address is not associated with an existing account.
- The user is not logged in.

### Main Flow

1. The user opens the registration form.
2. The user enters their full name, institutional email address, password, and password confirmation.
3. The user submits the registration form.
4. The system validates that the required fields have been completed.
5. The system converts the email address to lowercase and removes surrounding spaces.
6. The system validates that the email address ends in `@eafit.edu.co`.
7. The system verifies that the email address is not already registered, without distinguishing uppercase and lowercase letters.
8. The system validates that the password meets the security rules and that both passwords match.
9. The system creates the account with the Regular User role, using the institutional email address as the username.
10. The system displays a registration confirmation message and redirects the user to the login page.

### Acceptance Criteria

- Given an unregistered email address ending in `@eafit.edu.co`, when the user submits all required information, then the system creates a Regular User account.
- Given an email address that does not end in `@eafit.edu.co`, when the user submits the registration form, then the system rejects the registration and displays an institutional email validation message.
- Given an email address that is already registered, including the same address written with different uppercase or lowercase letters, when the user submits the registration form, then the system does not create a duplicate account and displays an error message.
- Given a password with fewer than 8 characters, a very common password, a password made only of numbers, or a password too similar to the user's name or email, when the user submits the form, then the system rejects the registration and explains the rule that was not met.
- Given two passwords that do not match, when the user submits the form, then the system rejects the registration and displays a validation message.
- Given one or more empty required fields, when the user submits the registration form, then the system prevents registration and identifies the incomplete fields.
- Given an authenticated user, when the user opens the registration page, then the system redirects them to the home page.

### Postconditions

- A new Regular User account is stored in the system, with its institutional email address in lowercase.
- The database does not allow two accounts with the same email address, even if other creation methods are used.
- The registered user can use their credentials to log in.

---

## FR02 — User Login

**Description:** As a registered user, I want to log in and log out using my credentials, so that I can access the functions associated with my role.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user has a registered account.
- The user's account is active.

### Main Flow

1. The user opens the login form, or is redirected to it after trying to open a page that requires an account.
2. The user enters their institutional email address and password.
3. The user submits the login form.
4. The system validates the submitted credentials, without distinguishing uppercase and lowercase letters in the email address.
5. The system identifies the role associated with the account.
6. The system starts an authenticated session.
7. The system redirects the user to the page they originally requested, or to the home page.
8. The system grants access to the functions associated with the user's role.
9. When the user selects Logout, the system ends the session and returns to the home page.

### Acceptance Criteria

- Given valid credentials for an active Regular User account, when the user submits the login form, then the system starts a Regular User session.
- Given valid credentials for an active Administrator account, when the user submits the login form, then the system starts an Administrator session.
- Given an email address written with different uppercase or lowercase letters, when the user submits valid credentials, then the system recognizes the account and starts the session.
- Given an incorrect email address or password, when the user submits the login form, then the system denies access and displays an authentication error message.
- Given an inactive account, when the user submits valid credentials, then the system denies access and displays the same authentication error message, without revealing whether the account exists.
- Given one or more empty required fields, when the user submits the login form, then the system prevents the login attempt and identifies the incomplete fields.
- Given a user who tried to open a page that requires an account, when they log in successfully, then the system returns them to that page.
- Given an authenticated user, when the user opens the login page, then the system redirects them to the home page.
- Given an authenticated user, when the user selects Logout, then the system ends the session and returns to the home page.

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
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated as a Regular User or Administrator.
- The user has access to the report creation function.
- At least one item category is available in the system.

### Main Flow

1. The user selects the option to create a lost item report.
2. The system displays the lost item report form.
3. The user selects how to describe the item: manually or with AI assistance (FR23).
4. The user enters the report title and the item description, or reviews the suggestion generated by AI (FR22).
5. The user selects an item category.
6. The user enters the date when the item was lost.
7. The user enters the location where the item was lost.
8. Optionally, the user attaches an image of the item (FR05).
9. The user submits the report.
10. The system validates the required information.
11. The system creates the report as a Lost Item report with Pending Review status.
12. The system displays a submission confirmation (FR17).

### Acceptance Criteria

- Given an authenticated user who completes all required fields, when the report is submitted, then the system creates a Lost Item report.
- Given a successfully created report, when the system stores it, then the report is associated with the authenticated user who created it.
- Given a successfully created report, when the system stores it, then its type is recorded as Lost and its status as Pending Review.
- Given a report submitted without an image, when all required fields are complete, then the system creates the report, because the image is optional.
- Given one or more missing required fields, when the user submits the form, then the system prevents report creation and identifies the incomplete fields.
- Given a date with an invalid format, when the user submits the form, then the system rejects the value and displays a validation message.
- Given a user who is not logged in, when they open the report form, then the system redirects them to the login page and returns them to the form after logging in.

### Postconditions

- A new Lost Item report exists in the system with Pending Review status.
- The report is associated with its creator and appears in their report history (FR16).
- The report contains its title, description, category, date, location, type, status, and optional image.
- The report is not publicly visible until an Administrator approves it (FR10).

---

## FR04 — Create Found Item Report

**Description:** As a Regular User, I want to create a found item report, so that the owner can identify and recover the item.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated as a Regular User or Administrator.
- The user has access to the report creation function.
- At least one item category is available in the system.

### Main Flow

1. The user selects the option to create a found item report.
2. The system displays the found item report form.
3. The user selects how to describe the item: manually or with AI assistance (FR23).
4. The user enters the report title and the item description, or reviews the suggestion generated by AI (FR22).
5. The user selects an item category.
6. The user enters the date when the item was found.
7. The user enters the location where the item was found.
8. The user attaches a photo of the item (FR05). The photo is required, because the person who found the item has it in hand and the photo helps the owner recognize it.
9. The user submits the report.
10. The system validates the required information.
11. The system creates the report as a Found Item report with Pending Review status.
12. The system displays a submission confirmation (FR17).

### Acceptance Criteria

- Given an authenticated user who completes all required fields, when the report is submitted, then the system creates a Found Item report.
- Given a successfully created report, when the system stores it, then the report is associated with the authenticated user who created it.
- Given a successfully created report, when the system stores it, then its type is recorded as Found and its status as Pending Review.
- Given a found item report without a photo, when the user submits it, then the system does not create the report and asks for a photo so the owner can recognize the item.
- Given one or more missing required fields, when the user submits the form, then the system prevents report creation and identifies the incomplete fields.
- Given a date with an invalid format, when the user submits the form, then the system rejects the value and displays a validation message.
- Given a user who is not logged in, when they open the report form, then the system redirects them to the login page and returns them to the form after logging in.

### Postconditions

- A new Found Item report exists in the system with Pending Review status.
- The report is associated with its creator and appears in their report history (FR16).
- The report contains its title, description, category, date, location, type, status, and image.
- The report is not publicly visible until an Administrator approves it (FR10).

---

## FR05 — Upload Item Image

**Description:** As a user creating or editing a report, I want to attach an image of the item, so that other users can identify it visually.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated.
- The user is creating a report or editing a report they are authorized to modify.
- The user has access to an image stored on their device.

### Main Flow

1. The user selects the option to attach an image.
2. The user selects an image from their device.
3. The system validates that the file is a real image in JPG, JPEG, or PNG format.
4. The system validates that the file is not larger than 5 MB.
5. The system associates the valid image with the report when the form is saved.
6. When the user edits the report, the system allows them to replace or remove the image.

### Acceptance Criteria

- Given a JPG, JPEG, or PNG image of 5 MB or less, when the user uploads it, then the system associates the image with the report.
- Given a file in another format, or a file that is not a real image, when the user attempts to upload it, then the system rejects the file and displays a format validation message.
- Given an image larger than 5 MB, when the user attempts to upload it, then the system rejects the file and displays a size validation message.
- Given a valid attached image, when the report is saved, then the image remains associated with that report.
- Given a Lost report without an image, when the form is submitted, then the system saves the report, because the image is optional for Lost reports.
- Given a new Found report without an image, when the form is submitted, then the system rejects it, because a photo is required to report a found item (FR04).
- Given an existing report, when its creator edits it, then they can replace the image with a new one or remove it.
- Given an image upload failure, when the system cannot associate the image with the report, then the system informs the user and does not display the upload as successful.

### Postconditions

- A valid uploaded image is associated with the corresponding report.
- The image can be displayed when users view the report and can be used by the AI description (FR22).

---

## FR06 — Browse Reports

**Description:** As a member of the EAFIT community, I want to browse approved lost and found reports, so that I can identify items that may be relevant to me.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The reports section is available. An account is not required to browse.

### Main Flow

1. The user opens the reports section.
2. The system retrieves reports with Active status.
3. The system orders the reports from newest to oldest.
4. The system displays summary information for each report: image, status, title, type, category, location, and date.
5. The system shows the reports with a photo as cards under **With photo**, and the reports without a photo as compact rows with their category icon under **Without photo** (NFR37).
6. The user can select **All as list** to see every report as a row, or **Photos first** to return to the default view.
7. The user browses the available reports and can open any of them (FR18).

### Acceptance Criteria

- Given that Active reports exist, when the user opens the reports section, then the system displays the available Active reports, from newest to oldest.
- Given a visitor who is not logged in, when they open the reports section, then the system displays the Active reports.
- Given a report with Pending Review, Rejected, or Recovered status, when the user opens the reports section, then the report is not displayed.
- Given that no Active reports exist, when the user opens the reports section, then the system displays an informative empty state.
- Given Active reports with and without a photo, when the reports section is displayed, then the reports with a photo appear first as cards and the others appear as rows.
- Given the **All as list** option, when the user selects it, then every Active report is displayed as a row and the search filters are kept.

### Postconditions

- The user can view the list of publicly available reports.

---

## FR07 — Search Items

**Description:** As a member of the EAFIT community, I want to search approved reports using relevant criteria, so that I can find lost or found items more efficiently.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The reports section is available. An account is not required to search.

### Main Flow

1. The user enters a keyword and, optionally, selects a category and a report type (Lost or Found).
2. The user submits the search criteria.
3. The system searches among reports with Active status.
4. The system looks for the keyword in the title, description, location, category, and report type, without distinguishing uppercase and lowercase letters.
5. The system displays the matching reports and keeps the selected filters visible.
6. The user can clear the filters to see all Active reports again.

### Acceptance Criteria

- Given a keyword that appears in the title, description, location, category, or type of one or more Active reports, when the user performs the search, then the system displays the matching reports.
- Given a selected category or report type, when the user performs the search, then the system displays only the Active reports that match those filters.
- Given search criteria that do not match any Active report, when the user performs the search, then the system displays an informative no-results message.
- Given a report with Pending Review, Rejected, or Recovered status, when the user performs a search, then the report is excluded from the results.
- Given empty search criteria, when the user performs the search, then the system displays the complete list of Active reports.
- Given applied filters, when the user selects Clear Filters, then the system displays the complete list of Active reports.

### Postconditions

- The user can view the reports that match the submitted criteria.

---

## FR08 — Contact Reporter

**Description:** As a Regular User, I want to contact the creator of an approved report, so that I can coordinate the identification or return of an item.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated.
- The report has Active status.
- The report was created by another user.

### Main Flow

1. The user opens an Active report.
2. The user selects the Contact Reporter option.
3. The system opens the internal contact form associated with the report.
4. The user writes and submits a message.
5. The system stores the message and associates it with the report.
6. The system sends an email notification to the report creator (FR15).
7. The system returns the user to the report and confirms that the message was sent.

### Acceptance Criteria

- Given an Active report created by another user, when the user selects Contact Reporter, then the system allows the user to send a message to the report creator.
- Given a report with Pending Review, Rejected, or Recovered status, when the user attempts to contact the report creator, then the system prevents the action.
- Given that the message is submitted successfully, when the system processes it, then the message is associated with the corresponding report and the creator receives an email notification.
- Given that the user is the report creator, when the user views the report, then the Contact Reporter option is not displayed, and opening the contact address directly is denied.
- Given an empty message or a message with only spaces, when the user attempts to submit it, then the system prevents submission and displays a validation message.
- Given a visitor who is not logged in, when they select Contact Reporter, then the system asks them to log in first.

### Postconditions

- A message associated with the report exists between the contacting user and the report creator.
- Personal contact information, such as the creator's email address, is not publicly exposed.

---

## FR09 — Access Administration Panel

**Description:** As an Administrator, I want to access the administration panel, so that I can perform moderation and management tasks.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated.
- The user has the Administrator role.
- The administrator account is active.

### Main Flow

1. The Administrator logs in to the application.
2. The Administrator selects the administration panel from the Administration menu.
3. The system verifies the user's role and account status.
4. The system displays the administration sections: report moderation, lost item statistics, categories, administrator accounts, and user accounts.

### Acceptance Criteria

- Given an authenticated user with the Administrator role, when the user opens the administration panel, then the system grants access.
- Given an authenticated Regular User, when the user attempts to access the administration panel, then the system denies access, returns the user to the previous page, and displays a message saying they do not have permission.
- Given a visitor who is not logged in, when they attempt to open the administration panel, then the system redirects them to the login page.
- Given an inactive Administrator account, when the user attempts to access the administration panel, then the system denies access.
- Given successful access, when the panel loads, then the moderation and management options available to the Administrator are displayed.
- Given a Regular User, when the navigation menu is displayed, then the Administration option is not shown.

### Postconditions

- The Administrator can access the authorized administration functions.

---

## FR10 — Moderate Reports

**Description:** As an Administrator, I want to review submitted reports, so that only appropriate reports become publicly visible.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 1 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The Administrator is authenticated.
- At least one report with Pending Review status exists.

### Main Flow

1. The Administrator opens the moderation section.
2. The system displays reports with Pending Review status, from newest to oldest.
3. The Administrator selects a report.
4. The system displays the report information and attached image.
5. The Administrator reviews the report and, if needed, edits or removes it (FR21).
6. The Administrator approves or rejects the report.
7. The system updates the report status.
8. The system records the responsible Administrator and the moderation time.
9. The system sends an email notification to the report creator (FR15).

### Acceptance Criteria

- Given a report with Pending Review status, when the Administrator approves it, then the system changes its status to Active.
- Given a report with Pending Review status, when the Administrator rejects it, then the system changes its status to Rejected.
- Given an approved report, when users browse reports, then the report is publicly visible.
- Given a rejected report, when users browse or search reports, then the report is not publicly visible.
- Given a moderation action, when the system updates the report, then the system records the responsible Administrator and the action timestamp.
- Given a report that is no longer pending, when an Administrator attempts to approve or reject it again, then the system prevents the action.
- Given a user without the Administrator role, when the user attempts to moderate a report, then the system denies the action.
- Given that no reports are pending, when the Administrator opens the moderation section, then the system displays an informative empty state.

### Postconditions

- The report status is updated to Active or Rejected.
- The moderation action is traceable.
- The report creator is notified of the result by email.

---

## FR11 — Edit Report

**Description:** As a user, I want to edit my own report, so that I can correct or update its information.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The user is authenticated.
- The user is the creator of the report.
- The report exists in the system and does not have Rejected status.

### Main Flow

1. The user opens one of their reports.
2. The user selects the Edit Report option.
3. The system displays the current report information.
4. The user modifies the title, description, category, date, location, or image.
5. The user submits the changes.
6. The system validates the updated information.
7. The system saves the changes.
8. The system preserves the report's current status.
9. The system returns the user to the report if it is Active, or to the reports list otherwise, and confirms the update.

### Acceptance Criteria

- Given that the authenticated user is the report creator, when the user submits valid changes, then the system updates the report.
- Given that the authenticated user is not the report creator, when the user attempts to edit the report, then the system denies the action.
- Given one or more invalid or empty required fields, when the user submits the changes, then the system prevents the update and identifies the invalid fields.
- Given an Active report, when the creator edits it, then the report remains Active and does not return to Pending Review.
- Given a Pending Review report, when the creator edits it, then the report remains Pending Review.
- Given a Recovered report, when the creator edits its information, then the report remains Recovered.
- Given a Rejected report, when the creator attempts to edit it, then the system denies the action, and the Edit Report option is not displayed.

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
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The user is authenticated.
- The user is the creator of the report.
- The report exists in the system.

### Main Flow

1. The user opens one of their reports.
2. The user selects the Delete Report option, which is placed apart from the other actions, in a **Danger zone** at the end of the report details.
3. The system displays a confirmation page with the report information and explains that the action cannot be undone.
4. The user confirms the deletion.
5. The system permanently deletes the report and the messages other users sent about it.
6. The system confirms the deletion and returns the user to the reports list.

### Acceptance Criteria

- Given that the authenticated user is the report creator, when the user confirms the deletion, then the report is permanently deleted from the application.
- Given that the authenticated user is not the report creator, when the user attempts to delete the report, then the system denies the action.
- Given that the user cancels the confirmation, when they return to the report, then the report remains unchanged.
- Given a deleted report, when a user browses or searches reports, then the report is not displayed.
- Given a deleted report, when its creator opens their report history, then the report no longer appears.
- Given a deleted report, when someone opens its previous address, then the system displays a message saying the page is not available.

### Postconditions

- The report and its contact messages no longer exist in the application.
- The report cannot be viewed, edited, or contacted.

---

## FR13 — Mark Item as Recovered

**Description:** As a report creator, I want to mark an item as recovered, so that other users know that the search or return process has ended.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The user is authenticated.
- The user is the creator of the report.
- The report has Active status.

### Main Flow

1. The user opens their Active report.
2. The user selects Mark as Recovered.
3. The system displays a confirmation page that explains the consequences.
4. The user confirms the action.
5. The system changes the report status from Active to Recovered and records the recovery date.
6. The system removes the report from the public list and search results.

### Acceptance Criteria

- Given an Active report owned by the authenticated user, when the user confirms the action, then the system changes the status to Recovered and records the recovery date.
- Given a report that is not owned by the authenticated user, when the user attempts to mark it as recovered, then the system denies the action.
- Given a report with Pending Review, Rejected, or Recovered status, when the user attempts to mark it as recovered, then the system prevents the action.
- Given a Recovered report, when users browse or search reports, then the report is not displayed.
- Given a Recovered report, when its creator opens their report history, then the report is still displayed with Recovered status.
- Given that the user cancels the confirmation, when they return to the report, then the report remains Active.

### Postconditions

- The report status is Recovered and its recovery date is stored.
- The report can no longer be contacted through the Contact Reporter function.

---

## FR14 — Manage Categories

**Description:** As an Administrator, I want to manage item categories, so that reports can be classified consistently.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated.
- The user has the Administrator role.
- The administration panel is available.

### Main Flow

1. The Administrator opens the category management section.
2. The system displays the current categories.
3. The Administrator selects the option to create, edit, or delete a category.
4. The Administrator enters or modifies the category name.
5. The system validates the information.
6. The system saves the change and displays a confirmation message.
7. The system updates the category list available in report forms.

### Acceptance Criteria

- Given a valid category name that does not already exist, when the Administrator creates it, then the category becomes available for report classification.
- Given an existing category, when the Administrator edits its name with valid information, then the system updates the category.
- Given a category name that already exists, including the same name with different uppercase or lowercase letters, when the Administrator attempts to create or rename a category, then the system rejects the action and displays a validation message.
- Given an empty category name or a name with only spaces, when the Administrator submits the form, then the system rejects it and displays a validation message.
- Given a category used by one or more reports, when the Administrator attempts to delete it, then the system prevents the deletion and explains that the category is in use.
- Given a category that is not used by any report, when the Administrator confirms the deletion, then the system deletes it.
- Given a Regular User, when the user attempts to access category management, then the system denies access.

### Postconditions

- The category list reflects the authorized change.
- Report creation and editing forms use the updated category list.
- The team can load the same set of default categories in any installation with a single command.

---

## FR15 — Email Notifications

**Description:** As a user, I want to receive email notifications about relevant activity on my reports, so that I can stay informed without continuously checking the application.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user has an active registered account.
- The user's institutional email address is available.
- A notification-triggering event occurs.

### Main Flow

1. A relevant event occurs in the application: a contact message, an approval, or a rejection.
2. The system identifies the report creator.
3. The system prepares an email notification containing the report title and the event information.
4. The system sends the notification to the creator's institutional email address.
5. If the delivery fails, the system records the error.

### Acceptance Criteria

- Given that another user contacts the creator of an Active report, when the message is submitted, then the system sends an email notification to the report creator that includes the message.
- Given that an Administrator approves a report, when the report status changes to Active, then the system sends an email notification to the report creator.
- Given that an Administrator rejects a report, when the report status changes to Rejected, then the system sends an email notification to the report creator.
- Given a failure while sending an email, when the failure occurs, then the system records the error without reversing the main application action.
- Given a notification-triggering event, when the system sends the email, then the message is addressed to the institutional email associated with the affected account.

### Postconditions

- The affected user receives an email notification when delivery succeeds.
- Delivery failures are recorded in the application log.

---

## FR16 — Report History

**Description:** As a user, I want to view the reports I have previously created, so that I can review their information and current status.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 2 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The user is authenticated.
- The user has access to the My Reports section.

### Main Flow

1. The user opens the My Reports section.
2. The system identifies the authenticated user.
3. The system retrieves the reports created by that user, from newest to oldest.
4. The system displays each report with its summary information and current status.
5. The system displays the actions available for each report according to its status.
6. The user selects a report to view its complete information.

### Acceptance Criteria

- Given an authenticated user who has created reports, when the user opens the My Reports section, then the system displays all reports associated with that user, from newest to oldest.
- Given reports with Pending Review, Active, Recovered, or Rejected status, when the report history is displayed, then each report is shown with its current status.
- Given a report in the history, when it is displayed, then only the actions allowed for its status are offered: Edit for all except Rejected, Mark as Recovered only for Active, and Delete.
- Given a user who has not created any reports, when the user opens the My Reports section, then the system displays an informative empty state with options to report a lost or found item.
- Given an authenticated user, when the report history is displayed, then the system does not include reports created by other users.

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
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated.
- The user has completed a lost or found item report form.
- The submitted report information satisfies the required validations.

### Main Flow

1. The user submits the completed report form.
2. The system validates the report information.
3. The system creates the report with Pending Review status.
4. The system displays a submission confirmation message.
5. The confirmation informs the user that the report is awaiting administrative review and will become public after approval.

### Acceptance Criteria

- Given a valid lost item report, when the user submits it successfully, then the system displays a confirmation message.
- Given a valid found item report, when the user submits it successfully, then the system displays a confirmation message.
- Given a successfully submitted report, when the confirmation is displayed, then it indicates that the report has Pending Review status and will become publicly visible after administrator approval.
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
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The selected report exists.
- The report is Active, or the user is its creator.

### Main Flow

1. The user selects a report from a report list, search result, or report history.
2. The system retrieves the complete information associated with the report.
3. The system displays the report title, description, category, type, date, location, and status.
4. The system displays the attached image, if there is one.
5. The system displays the creator as "BackToYou community member", without their name or email.
6. The system displays the actions available to the user according to their relationship with the report.
7. For an Active report, the system displays a safe handover guide: meet at a campus security point or another busy place, ask for a detail only the owner knows, and never share passwords or personal documents.
8. When the report has no image, the system displays its category icon instead (NFR37).

### Acceptance Criteria

- Given an Active report, when any user opens it, including visitors who are not logged in, then the system displays its complete information.
- Given a report selected by its creator from the My Reports section, when the creator opens it, then the system displays its complete information and current status, whatever that status is.
- Given a report with an attached image, when the report details are displayed, then the corresponding image is shown.
- Given a report without an image, when the report details are displayed, then the remaining report information is still shown.
- Given a report that does not exist, or that is not Active and belongs to another user, when someone attempts to open it, then the system returns them to the previous page with a neutral message saying the page is not available, without revealing whether the report exists.
- Given an Active report created by another user, when an authenticated user views it, then the Contact Reporter action is available.
- Given a report owned by the authenticated user, when its details are displayed, then the creator's actions are available: Edit Report, Mark as Recovered, and Delete Report, according to the report status.
- Given any report, when its details are displayed, then the creator's name and email address are not shown.
- Given an Active report, when its details are displayed, then the system shows the safe handover guide.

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
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The Administrator is authenticated.
- The Administrator has access to the user management section.
- At least one Regular User account exists in the system.

### Main Flow

1. The Administrator opens the user management section.
2. The system displays the registered Regular User accounts, ordered by email.
3. The Administrator searches for an account by name or email, or selects one from the list.
4. The system displays the account information and current status.
5. The Administrator selects Activate or Deactivate.
6. The system displays a confirmation page that explains the consequences.
7. The Administrator confirms the action.
8. The system updates the account status.
9. The system records the responsible Administrator and the time of the change.

### Acceptance Criteria

- Given an active Regular User account, when the Administrator confirms its deactivation, then the system changes the account status to inactive.
- Given an inactive Regular User account, when the Administrator confirms its activation, then the system changes the account status to active.
- Given an inactive account, when the user attempts to log in, then the system denies access.
- Given a user who is logged in when their account is deactivated, when they open any page, then the system closes their session immediately.
- Given a reactivated account and valid credentials, when the user logs in, then the system grants access to the Regular User functions.
- Given a search by name or email, when the Administrator submits it, then the system displays only the matching Regular User accounts.
- Given an Administrator account, when the Administrator opens the user management section, then that account is not listed there; Administrator accounts are managed in FR20.
- Given a Regular User, when the user attempts to access the user management section, then the system denies access.
- Given an administrative account status change, when the system completes the action, then it records the responsible Administrator and timestamp.
- Given that the Administrator cancels the confirmation, when they return to the list, then the user account remains unchanged.

### Postconditions

- The selected Regular User account reflects the updated status.
- The account management action is traceable.
- The reports of a deactivated user keep their current status.

---

## FR20 — Manage Administrator Accounts

**Description:** As an Administrator, I want to create, edit, activate, and deactivate administrator accounts, and grant or revoke Administrator privileges, so that administrative responsibilities can be assigned and controlled securely.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 3 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The user is authenticated as an active Administrator.
- The account being managed exists in the system, except when creating a new administrator.

### Main Flow

1. The Administrator opens the administrator management section.
2. The system displays all accounts with their name, email, role, and status.
3. The Administrator selects one of these actions:
   - **New Administrator:** enters the full name, institutional email, and password of a new account.
   - **Edit:** changes the name or institutional email of an administrator.
   - **Activate or Deactivate:** changes the status of an administrator account.
   - **Grant Admin or Revoke Admin:** changes the role of an account.
4. For status and role changes, the system displays a confirmation page.
5. The Administrator confirms the action.
6. The system validates that the action does not leave the application without an active Administrator.
7. The system applies the change.
8. The system records the responsible Administrator and the time of the change.

### Acceptance Criteria

- Given valid information, when an Administrator creates a new administrator account, then the system creates it with the Administrator role, using the institutional email as the username.
- Given an email that does not end in `@eafit.edu.co`, or that is already used by another account, when an Administrator creates or edits an account, then the system rejects the action and displays a validation message.
- Given an administrator account, when an Administrator edits its name or email with valid information, then the system saves the change, and the account logs in with the new email.
- Given an eligible Regular User account, when an Administrator grants Administrator privileges, then the system assigns the Administrator role to that account.
- Given an Administrator account, when an Administrator revokes its privileges, then the system changes the account to the Regular User role.
- Given an active administrator account, when an Administrator confirms its deactivation, then the account can no longer log in, and any open session is closed.
- Given an inactive administrator account, when an Administrator confirms its activation, then the account can log in again.
- Given the last active Administrator account, when an attempt is made to revoke its privileges, deactivate it, or delete it, then the system prevents the action and explains why.
- Given an Administrator who revokes their own privileges, when the change is saved, then the system takes them to the home page with a message, instead of showing a page they can no longer access.
- Given an Administrator who deactivates their own account, when the change is saved, then the system logs them out and takes them to the login page.
- Given a Regular User, when the user attempts to access the administrator management section, then the system denies access.
- Given a successful role or status change, when the system completes the action, then it records the responsible Administrator and timestamp.
- Given that the Administrator cancels the confirmation, when they return to the list, then the selected account remains unchanged.
- Given the Django administration site, when an account role or status is changed there, then the same rules apply: the last active Administrator is protected and the change is recorded.

### Postconditions

- The selected account reflects the requested change.
- At least one active Administrator remains in the application.
- The role and status management actions are traceable.

---

## Additional Requirements (FR21–FR26)

FR01–FR20 are the 20 prioritized requirements of the project. The following requirements were added to the backlog afterwards: **FR21–FR25 were delivered in Sprint 3**, and **FR26 is planned for Sprint 4**.


## FR21 — Edit and Remove Pending Reports

**Description:** As an Administrator, I want to edit or remove a report while it is still pending review, so that I can correct small mistakes before publishing it or discard reports that should never become public.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 3 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

> FR21 was originally listed as *Dashboard Statistics*. It was redefined in Sprint 3 to describe the moderation tools that the application implements. The statistics view is covered by FR25.

### Preconditions

- The user is authenticated as an active Administrator.
- The report exists and has Pending Review status.

### Main Flow

1. The Administrator opens a pending report from the moderation section (FR10).
2. The Administrator selects **Edit** or **Remove**.
3. **Edit:** the system displays the report fields with their current values. The Administrator corrects the information and saves it. The system keeps the report in Pending Review and returns to the review page.
4. **Remove:** the system displays a confirmation page that explains that the action cannot be undone. The Administrator confirms, and the system permanently deletes the report.
5. The system displays a confirmation message.

### Acceptance Criteria

- Given a Pending Review report, when an Administrator saves valid changes, then the system updates the report and keeps its Pending Review status.
- Given invalid or empty required fields, when the Administrator saves the changes, then the system prevents the update and identifies the invalid fields.
- Given a Pending Review report, when an Administrator confirms its removal, then the system permanently deletes it, and it never becomes publicly visible.
- Given the removal confirmation page, when the Administrator opens it without confirming, then the report is not deleted.
- Given a report that is Active, Recovered, or Rejected, when an Administrator attempts to edit or remove it through these options, then the system prevents the action.
- Given a Regular User, when they attempt to edit or remove a pending report through these options, then the system denies access.

### Postconditions

- An edited report keeps its Pending Review status until it is approved or rejected.
- A removed report no longer exists in the application, and its creator is not notified.

---

## FR22 — AI-Based Object Description

**Description:** As a user creating a report, I want the system to suggest a title, description, and category based on the photo of my item, so that I can create a complete and accurate report with less effort.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 3 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

> **Changed after Sprint 3:** the description service moved from Hugging Face to **Ollama**, which runs a vision model (`gemma3:4b` by default) on the same computer as the application, with no usage cost.

### Preconditions

- The user is authenticated.
- The user is creating a Lost or Found report.
- The user has selected the AI-assisted description method (FR23).
- The AI service (Ollama with a vision model) is running and has the model available.

### Main Flow

1. The user uploads a photo of the item.
2. The user selects **Suggest description with AI**.
3. The system validates that the photo is a JPG, JPEG, or PNG image of 5 MB or less.
4. The system sends the photo, the report type, and the list of existing categories to the AI description service (the vision model running in Ollama).
5. The system receives a suggested title, description, and category.
6. The system fills the corresponding report fields and indicates that they were generated automatically.
7. The user reviews, edits, or discards the suggestions.
8. The user submits the report.

### Acceptance Criteria

- Given a valid photo, when the user requests an AI suggestion, then the system fills the title, description, and category fields with suggested values.
- Given AI-generated suggestions, when they are displayed, then the user can edit or replace every suggested field before submitting.
- Given AI-generated suggestions, when the user has not submitted the form, then the system does not create the report.
- Given a suggested category that does not exist in the system, when the suggestions are applied, then the category field is left for the user to select.
- Given a photo that shows personal data, such as a name or a student ID number, when the AI describes it, then the suggestion does not copy that data.
- Given that the AI service is unavailable, fails, or takes longer than its maximum waiting time (3 minutes by default), when the user requests a suggestion, then the system displays an informative message and keeps the form available to complete manually.
- Given a photo that does not clearly show an item, when the AI cannot identify it, then the system informs the user and keeps the form editable.
- Given a file that is not a valid image or is larger than 5 MB, when the user requests a suggestion, then the system rejects it without contacting the AI service.
- Given that the AI service is not running or does not have the model, when the form is displayed, then the AI button is disabled and the form works manually.

### Postconditions

- The report form contains AI-suggested information reviewed by the user.
- The report is created only after the user submits it.
- The report follows the standard moderation workflow (Pending Review).

### Future Improvements

- Offer the AI suggestion when editing an existing report, not only when creating one.

---

## FR23 — Description Method Selection

**Description:** As a user creating a report, I want to choose whether to describe my item manually or with AI assistance, so that I can create my report in the way that is most convenient for me.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 3 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated.
- The user is creating a Lost or Found report.

### Main Flow

1. The user opens the report creation form.
2. The system displays the description methods **Manual** and **AI-assisted**, with Manual selected by default.
3. The user selects a description method.
4. If the user selects Manual, the system displays the report fields without the AI controls.
5. If the user selects AI-assisted, the system displays the AI controls described in FR22.
6. The user can change the method at any time before submitting the report.
7. The user completes and submits the report.

### Acceptance Criteria

- Given the report creation form for a Lost or Found item, when it is opened, then the system displays the Manual and AI-assisted options, with Manual selected.
- Given that the user selects Manual, when the form is displayed, then the user can complete all fields without using AI.
- Given that the user selects AI-assisted, when the form is displayed, then the system shows the AI controls.
- Given that the AI service is not available, when the user selects AI-assisted, then the AI controls are disabled with an explanation, and the user can still complete the form manually.
- Given that the user switches between methods, when the change is made, then the information already entered in the form is kept.
- Given a submission without a method, when the system receives it, then it treats the method as Manual.
- Given an invalid method value, when the form is submitted, then the system rejects it.

### Postconditions

- The report is created with the information completed by the user, using the selected method.
- The user can always complete a report manually.

---

## FR24 — Recent Reports Feed

**Description:** As a member of the EAFIT community, I want to see the most recently published reports on the home page, so that I can quickly identify items that may be relevant to me.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 3 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is on the BackToYou home page. An account is not required.

### Main Flow

1. The user opens the home page.
2. The system retrieves the Active reports.
3. The system orders them by publication date, from newest to oldest.
4. The system displays up to 6 reports in the **Recently Published Reports** section.
5. For each report, the system displays the image, status, title, type, category, location, and date.
6. The user selects a report to see its details (FR18), or selects **Browse All Reports** to open the full list (FR06).

### Acceptance Criteria

- Given several Active reports, when the home page is opened, then the system displays them ordered from the most recently published.
- Given reports in Pending Review, Rejected, or Recovered status, when the feed is displayed, then those reports are not included.
- Given more than 6 Active reports, when the feed is displayed, then only the 6 most recent reports are shown, together with the option to browse all reports.
- Given no Active reports, when the home page is opened, then the system displays an informative message instead of the feed.
- Given a report in the feed, when the user selects it, then the system opens its report details.
- Given a visitor who is not logged in, when they open the home page, then the feed is displayed.

### Postconditions

- The user can view and access the most recent Active reports.
- No report information is modified by viewing the feed.

---

## FR25 — Lost Item Statistics Dashboard

**Description:** As an Administrator, I want to see statistics about lost item reports, so that I can understand how many items are reported, how many are recovered, and which categories are lost most often.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 3 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user is authenticated as an active Administrator.

### Main Flow

1. The Administrator opens **Lost Item Statistics** from the administration panel.
2. The system counts all stored Lost reports and how many are Active, Recovered, Pending Review, and Rejected.
3. The system calculates the recovery rate: Recovered divided by Active plus Recovered.
4. The system displays the number of Lost reports by category.
5. The system displays the number of Lost reports submitted in each of the last 12 calendar months, marking the current month as partial.

### Acceptance Criteria

- Given stored Lost reports, when the Administrator opens the dashboard, then the system displays the total and the count for each status.
- Given Active and Recovered Lost reports, when the recovery rate is displayed, then it is calculated as Recovered ÷ (Active + Recovered); Pending Review and Rejected reports are excluded.
- Given no Active or Recovered Lost reports, when the dashboard is displayed, then the recovery rate is shown as not available instead of a misleading value.
- Given Lost reports in several categories, when the dashboard is displayed, then the system shows the number of reports per category, from highest to lowest.
- Given Lost reports created in different months, when the dashboard is displayed, then the system shows the monthly totals for the last 12 months.
- Given that no Lost reports exist, when the dashboard is displayed, then the system shows an informative message instead of empty charts.
- Given deleted reports, when statistics are calculated, then they are not included.
- Given a Regular User, when the user attempts to access the statistics dashboard, then the system denies access.

### Postconditions

- The Administrator can view up-to-date statistics about Lost reports.
- No report information is modified by viewing the statistics.

### Future Improvements

- Statistics for Found reports.
- Filters by date range, report type, and category.
- The locations with the highest number of reports.

---

## FR26 — In-App Report Review Notification

**Description:** As a user, I want to see inside BackToYou when an Administrator approves or rejects my report, and why it was rejected, so that I know whether my report is public or needs to be corrected.

| Attribute | Value |
|-----------|-------|
| **Priority** | Won't for now |
| **Sprint** | Sprint 4 |
| **Status** | Pending |
| **Responsible** | Isabel Acevedo Acosta |

> The email notification for approved and rejected reports was delivered in Sprint 2 as part of FR15. FR26 covers only what is still pending: the in-app notification and the rejection reason.

### Preconditions

- The user has created a report.
- The report has Pending Review status.
- An Administrator reviews the report.

### Main Flow

1. The Administrator approves or rejects the report. When rejecting it, the Administrator writes the reason.
2. The system updates the report status to Active or Rejected.
3. The system creates a notification for the report creator with the report title, the result, the review date, and, if rejected, the reason.
4. The system shows the notification in the creator's My Reports section.
5. The system includes the rejection reason in the email notification (FR15).
6. The user opens the notification and accesses the report details.

### Acceptance Criteria

- Given a Pending Review report, when an Administrator approves it, then the creator sees an in-app notification that the report is now public.
- Given a Pending Review report, when an Administrator rejects it, then the system requires a rejection reason, and the creator sees it in the notification and in the email.
- Given a notification, when the user opens it, then the system displays the related report details.
- Given that the email cannot be delivered, when the review is completed, then the review result is saved and the in-app notification remains visible.
- Given a notification about a report, when another user attempts to view it, then the system denies access.
- Given a report that was already reviewed, when no status change occurs, then the system does not create a duplicate notification.

### Postconditions

- The report creator is informed of the review result inside the application.
- A rejected report keeps the reason written by the Administrator.

---

## NFR27 — Layout and Page Centering

**Description:** As a user, I want every page of BackToYou to be centered and consistently organized on any screen size, so that the application looks orderly and is comfortable to use on a computer or a phone.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 3 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- All pages extend the shared base template.

### Main Flow

1. The system places the header, the content, and the footer of every page inside the same centered container, with a maximum width of 1120 px.
2. The system applies side margins of 32 px on wide screens and 16 px on screens of 600 px or less.
3. On screens of 1080 px or less, the system replaces the horizontal menu with a **Menu** button that opens the options as a vertical list.
4. The system displays report cards in 4 columns on wide screens, 2 columns from 1080 px, and 1 column from 599 px.
5. The system centers forms (up to 680 px wide). Report details use the width of the container, with the photo and the information side by side on wide screens and one below the other on small screens.
6. The system applies a spacing scale based on multiples of 4 px between sections.

### Acceptance Criteria

- Given a screen wider than 1120 px, when any page is displayed, then its content is horizontally centered with equal empty space on both sides.
- Given any page, when it is displayed, then the header, content, and footer start and end at the same horizontal edges.
- Given a screen width of 360 px, when any page is displayed, then there is no horizontal scrolling and all content remains visible.
- Given a screen of 1080 px or less, when the page is displayed, then the navigation is shown behind a Menu button.
- Given the report list, when it is displayed on desktop, tablet, or mobile, then the cards use 4, 2, or 1 columns respectively.
- Given cards in the same row, when they are displayed, then they share the same height and their action buttons are aligned at the bottom.
- Given a data table on a small screen, when it is wider than the screen, then it scrolls inside its panel and the page does not scroll sideways.
- Given a page with little content, when it is displayed, then the footer stays at the bottom of the screen.
- Given forms, when they are displayed, then they are centered and do not exceed 680 px.
- Given the report details on a small screen, when they are displayed, then the photo and the information are shown one below the other.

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
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The brand manual defines the approved palette: **Salvia** (base) and **Ciruela** (accent).

### Main Flow

1. The development team defines the palette as color variables in the global stylesheet.
2. The system applies the Salvia tones to text, backgrounds, surfaces, borders, and primary actions.
3. The system applies the Ciruela tones only to the approved accent elements.
4. The team verifies the contrast of text and background combinations.

**Base palette — Salvia**

| Token | Hex | Use in the application |
|-------|-----|------------------------|
| Salvia 900 | `#1C2621` | Main text, headings, primary buttons, and the *Lost* label |
| Salvia 800 | `#2B3B33` | Text of success messages |
| Salvia 700 | `#3F564A` | Secondary text, metadata, icons, and the line of success messages |
| Salvia 500 | `#647C6E` | Dashed border of the *Pending Review* label |
| Salvia 300 | `#A3B5A9` | Strong borders |
| Salvia 200 | `#CDD9D0` | Borders and dividers |
| Salvia 100 | `#E6EDE8` | Soft buttons and secondary surfaces |
| Salvia 50 | `#F5F8F5` | Page background |

**Accent palette — Ciruela**

| Token | Hex | Use in the application |
|-------|-----|------------------------|
| Ciruela 500 | `#56425C` | Logo mark, highlighted word of headlines, small labels above titles, links, secondary buttons (outline), destructive actions (filled), *Found* and *Rejected* labels, error message text |
| Ciruela 300 | `#B2A3B6` | Accent on dark backgrounds, such as the footer |
| Ciruela 200 | `#D8CEDA` | Background of the *Found* label and filled detail of the category icons |
| Ciruela 100 | `#EDE7EE` | Background of error messages and of the fields filled by the AI description |

> Secondary text uses Salvia 700 instead of Salvia 500, because Salvia 500 over the Salvia 50 page background does not reach the minimum contrast for small text.

### Acceptance Criteria

- Given any page of the application, when it is displayed, then all colors come from the approved Salvia and Ciruela tones.
- Given the Ciruela accent, when it is used, then it appears only in the logo mark, the highlighted word of headlines and the small labels above them, links, secondary and destructive buttons, role and status labels, the details of the category icons, and error messages.
- Given a destructive action (delete, reject, remove, revoke, deactivate), when its button is displayed, then it uses filled Ciruela 500, while secondary buttons use a Ciruela outline, so the two can be told apart without using red.
- Given any text over a background, when its contrast is measured, then it meets WCAG AA (at least 4.5:1 for normal text and 3:1 for large text).
- Given a new component, when it is styled, then it uses the palette variables and not new color values.

### Postconditions

- The application uses a single, documented color palette.
- The palette is defined in one place and can be updated globally.

### Future Improvements

- A distinct color and shape for each report status was delivered in Sprint 4 (NFR32).

---

## NFR29 — Typography

**Description:** As a user, I want the text of BackToYou to follow a clear typographic hierarchy, so that I can quickly identify titles, content, and secondary information.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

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
| Home question ("What did you lose?") | DM Serif Display | 120 px / 60 px, never wider than 12 % of the screen | Regular |
| Page heading of the main views | DM Serif Display | 60 px / 44 px | Regular |
| Page title (H1) | DM Serif Display | 48 px / 36 px | Regular |
| Section title (H2) | DM Serif Display | 36 px / 30 px | Regular |
| Subsection title (H3) | DM Serif Display | 28 px / 24 px | Regular |
| Card title | DM Serif Display | 22 px / 20 px | Regular |
| Body text | DM Sans | 16 px | Regular |
| Secondary text and metadata | DM Sans | 14 px | Regular |
| Labels, navigation, and status badges | DM Sans (uppercase, letter-spaced) | 11–12 px | Semibold / Bold |

> **Updated in Sprint 4:** the editorial design (NFR38) enlarged the headings and moved card titles to DM Serif Display. The table shows the scale used by the application.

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
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Isabel Acevedo Acosta |

> **Delivered in Sprint 4:** the header shows the horizontal logo, which changes to the **BTY** monogram on small screens, and the monogram is used as the browser favicon. The logo files are currently PNG images.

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
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

> **Already delivered in Sprint 3:** the interface text is in English; buttons and links use the same capitalization; destructive actions ask for confirmation; lists show empty states; pages without permission or that do not exist show a notice instead of an error page.

### Preconditions

- All pages extend the shared base template.
- The layout (NFR27) and palette (NFR28) are applied.

### Main Flow

1. The system displays the same navigation bar on every page for the same user role.
2. The system uses the same terms for the same concepts throughout the application: *Lost*, *Found*, *Pending Review*, *Active*, *Recovered*, and *Rejected*.
3. The system displays all interface text in English, with the same capitalization for buttons and links.
4. After every action (create, edit, delete, approve, reject, contact), the system displays a success or error message in the same position and format.
5. Before every destructive or irreversible action, the system requests confirmation using the same confirmation pattern.
6. When a list has no results, the system displays an empty state that explains the situation and suggests the next action.
7. When a user opens a page they are not allowed to see, or a page that does not exist, the system returns them to the previous page with a short notice.

### Acceptance Criteria

- Given any page, when it is displayed, then the navigation bar shows the same options for the same user role and highlights the current section.
- Given a report status, when it is displayed on any page, then it uses the same name and the same visual label.
- Given any page, when it is displayed, then all interface text is written in English, and buttons and links follow the same capitalization.
- Given a completed action, when the page is updated, then a message confirms the result in the same position used by the rest of the application.
- Given a destructive action such as deleting a report or deactivating an account, when the user selects it, then the system asks for confirmation before executing it.
- Given a list without results, when it is displayed, then the system shows an empty state with guidance instead of a blank area.
- Given a page the user is not allowed to see, when they open it, then the system returns them to the previous page with the notice "You don't have permission to access that page."
- Given a page that does not exist or is not available, when the user opens it, then the system returns them to the previous page with the neutral notice "That page is not available."
- Given any form, when it is displayed, then labels, required fields, error messages, and buttons follow the same structure and placement.

### Postconditions

- Users can predict how each section works based on the rest of the application.
- Terminology, feedback, and navigation are consistent across all pages.

### Delivered in Sprint 4

- The navigation bar highlights the current section, and only one section at a time.

---

## NFR32 — UI Components and Interaction States

**Description:** As a user, I want buttons, cards, forms, and status labels to look and behave the same across the application, so that I can recognize them and understand how to interact with them.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

> **Already delivered in Sprint 3:** primary buttons in dark Salvia, secondary buttons with a Ciruela outline, destructive buttons in filled Ciruela, links in Ciruela, hover states on buttons and menu items, a visible focus indicator on form fields, and a disabled state for the AI button.

### Preconditions

- The layout (NFR27) and palette (NFR28) are applied.
- The base template and global stylesheet are shared by all pages.

### Main Flow

1. The development team defines reusable styles for buttons, links, cards, form fields, status labels, navigation, and messages.
2. The system displays the **primary button** in solid Salvia 900 with light text for the main action of each page.
3. The system displays **secondary buttons** with a Ciruela 500 outline and **destructive buttons** in filled Ciruela 500.
4. The system displays **text links** in Ciruela 500.
5. The system displays **cards** without a box, following the editorial style (NFR38): the photo, or the category icon on white with a thin border, followed by the report number, the labels, the title, and the data.
6. The system displays a distinct label for each report type and status: *Lost*, *Found*, *Active*, *Recovered*, *Pending Review*, and *Rejected*.
7. The system applies subtle hover, focus, and disabled states to every interactive element.
8. The system displays success and error messages with the palette tones and a clear text explanation.

### Acceptance Criteria

- Given any page, when it has a main action, then that action uses the primary button style.
- Given buttons of the same type, when they are displayed on different pages, then they share the same color, size, corner radius (2 px), and typography.
- Given a report status, when its label is displayed, then each type and status has its own color and shape: *Lost* (solid Salvia 900 with light text), *Found* (Ciruela 200 with Ciruela 500 text), *Active* (Salvia 900 outline), *Recovered* (Salvia 200), *Pending Review* (dashed Salvia 500 border), and *Rejected* (Ciruela 500 outline).
- Given an interactive element, when the user hovers over it, then it shows a subtle tonal change.
- Given an interactive element, when it receives keyboard focus, then it shows a visible focus indicator.
- Given a disabled button, when it is displayed, then it looks inactive and cannot be activated.
- Given a form field with an error, when the form is validated, then the field is highlighted and an explanatory message appears next to it.
- Given a user who prefers reduced motion, when animations would run, then they are disabled or minimized.

### Postconditions

- Components look and behave consistently throughout the application.
- New pages can be built reusing the defined components.

### Delivered in Sprint 4

- A distinct label for each report type and status.
- A visible focus indicator on buttons and links, not only on form fields.
- Respect for the reduced-motion preference.


## NFR33 — Application Performance

**Description:** As a user, I want BackToYou to load pages and respond to my actions quickly, so that I can report and find items without long waits.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 4 |
| **Status** | In progress |
| **Responsible** | Isabel Acevedo Acosta |

> **Already delivered:** the AI description (FR22) shows a loading indicator and stops waiting after 3 minutes; the home page feed (FR24), the report history (FR16), and the public report list (FR06) load each report's category in the same database query.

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

### Pending for Sprint 4

- Pagination of the report list.
- Loading each report's category in the same query in the moderation list.
- Reduced image versions for lists.
- Browser caching of static files in production.

---

## NFR34 — Security and Privacy

**Description:** As a member of the EAFIT community, I want BackToYou to protect my account and my personal information, so that I can use the application without exposing my data.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 3 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The application is configured with its secret values outside the source code.

### Main Flow

1. The system stores passwords only as secure hashes.
2. The system protects every form against cross-site request forgery.
3. The system reads secret values, such as the application secret key and the password of the email account that sends the notifications, from configuration files that are excluded from the repository.
4. The system never displays the email address or name of a report creator to other users.
5. The system responds to unavailable reports with the same neutral message, whether they exist or not.
6. The system instructs the AI service not to copy personal data visible in photos.
7. The system greets the logged-in user by their first name and never shows their email address in the header.

### Acceptance Criteria

- Given a stored account, when its data is inspected, then the password is saved only as a hash and never as plain text.
- Given a form submitted without a valid security token, when the system receives it, then it rejects the request.
- Given the source code repository, when it is reviewed, then it does not contain passwords, secret keys, or service tokens.
- Given any report, when another user views it, then the creator appears only as "BackToYou community member".
- Given a report that is pending or rejected and belongs to another user, when someone opens its address, then the system shows the same neutral message used for reports that do not exist.
- Given an inactive account, when someone tries to log in with it, then the system shows the same message used for wrong credentials, without revealing that the account exists.
- Given a function restricted to administrators, when a Regular User tries to use it, then the system denies access.
- Given a logged-in user, when any page is displayed, then the header greets them by their first name and does not show their email address.

### Postconditions

- Personal information and credentials are not exposed through the application or the repository.

---

## NFR35 — Automated Testing

**Description:** As the development team, we want every requirement to be covered by automated tests, so that new changes do not break what already works.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprints 1–3 |
| **Status** | Done |
| **Responsible** | Sara Ruiz · Isabel Acevedo Acosta |

### Preconditions

- The project includes a test settings file that runs the tests with a separate temporary database.

### Main Flow

1. For each requirement, the team writes automated tests based on its acceptance criteria.
2. Before uploading changes, the team runs the full test suite.
3. Tests that use external services, such as the AI description or email, simulate those services, so they run without internet and without cost.

### Acceptance Criteria

- Given a delivered functional requirement, when the test suite is reviewed, then there are automated tests for its acceptance criteria.
- Given the full test suite, when it is run, then all tests pass before changes are uploaded to the main branch.
- Given a test that depends on an external service, when it is run, then it does not call the real service.
- Given the test suite, when it is run, then it does not modify the team's local database.

### Postconditions

- The application has 323 automated tests at the end of Sprint 3.
- Regressions are detected before they reach the main branch.

---

## NFR36 — Motion and Animations

**Description:** As a user, I want the application to respond to my actions with soft and consistent movements, so that it feels calm, clear, and pleasant to use.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The palette (NFR28) and components (NFR32) are applied.
- The brand manual defines the motion principles.

### Main Flow

1. The development team defines shared motion values: durations and easing curves.
2. The system applies short transitions to hover, focus, and selection changes.
3. The system animates elements that appear or open, such as the mobile menu and system messages.
4. The system displays a loading indicator for operations that take more than a moment.
5. The system disables animations for users who prefer reduced motion.
6. When the user moves to another page, the browser fades smoothly from one page to the other, when it supports it.
7. When the creator marks a report as recovered, the confirmation message fills with Salvia and shows a check, as a small celebration.
8. On the home page, the community numbers count up from 0 the first time they are seen.

| Use | Duration | Easing |
|-----|----------|--------|
| Hover and color changes | 150 ms | ease-in-out |
| Menus, messages, and cards | 250 ms | ease-out — `cubic-bezier(0.2, 0, 0, 1)` |
| Sections appearing on page load, one after another 60 ms apart | 400 ms | ease-out — `cubic-bezier(0.2, 0, 0, 1)` |
| Elements that leave or fade | 150–400 ms | ease-in — `cubic-bezier(0.4, 0, 1, 1)` |

### Acceptance Criteria

- Given a button or report card, when the user hovers over it, then it changes tone and rises slightly in no more than 250 ms.
- Given the mobile menu, when the user opens it, then it slides down smoothly instead of appearing suddenly.
- Given a success or error message, when it appears, then it slides in softly from the top.
- Given an operation that takes more than one second, such as the AI description, when it is running, then the system shows an animated loading indicator.
- Given any animation, when it runs, then it lasts no more than 500 ms and does not loop without a user action.
- Given a user whose device has the reduced-motion preference enabled, when any animation would run, then the change happens instantly.

### Postconditions

- Interface movements are consistent across the application and never delay the user.

---

## NFR37 — Category Iconography

**Description:** As a user, I want each item category to have its own icon, so that I can recognize categories quickly in filters and reports.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

> The icon set was designed during Sprint 3 for the brand manual: line icons on a 24 × 24 px grid, with a 1.5 px stroke, rounded corners, and one detail filled in Ciruela 200.

### Preconditions

- The brand manual defines the icon style and the icon for each default category.

### Main Flow

1. The development team draws the brand manual icons in the application as inline SVG, so they take the text color of each place.
2. The system displays the category icon next to the category name in the home page shortcuts, the report list, the report details, and My Reports.
3. In the report list, the category filter is a row of tiles, each with its icon and name, plus an **All** tile. The selected tile is filled in dark.
4. When a report has no photo, the system displays its category icon on a white background with a thin border and the label **No photo**.
5. When a category has no specific icon, the system uses the general "Other" icon.

### Acceptance Criteria

- Given a default category, when it is displayed in a filter or a report, then its icon appears next to its name.
- Given a report without a photo, when it is displayed in a list, then it shows the category icon on a white background with a thin Salvia 200 border and the label "No photo", instead of an empty space.
- Given the report list, when the category filter is displayed, then each category appears as a tile with its icon and name, and the selected category is filled in dark.
- Given a category tile, when the user selects it with the mouse or by touch, then the list is filtered at once; with the keyboard, the arrow keys mark it and Search applies it.
- Given a category created by an Administrator without a specific icon, when it is displayed, then the "Other" icon is used.
- Given any icon, when it is displayed, then it uses only colors from the approved palette.
- Given an icon, when a screen reader reaches it, then it is ignored, because the category name is always written next to it or in the same card or row.

### Postconditions

- Categories are recognizable by name and by icon throughout the application.

---

## NFR38 — Editorial Page Design

**Description:** As a user, I want the main pages of BackToYou to follow a calm and elegant editorial style, so that the application feels like a careful service of the EAFIT community.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

> During Sprint 3 the team designed three proposals for each main view and chose the **editorial style**. It was applied in Sprint 4 to every page: a newspaper-style header on the home page, serif headlines, small uppercase labels, and thin lines instead of boxes.

### Preconditions

- The layout (NFR27), palette (NFR28), and typography (NFR29) are applied.
- The team has chosen one design proposal for each main view.

### Main Flow

1. The development team applies the editorial design to every view: Home, Reports, Report details, Create Report, My Reports, Login, Register, the password pages, and the administration pages.
2. On the home page, the system displays a newspaper-style header: the date, the centered logo, and the navigation in uppercase between a double and a single line. The other pages use a compact header with the logo on the left and the navigation on the right.
3. The system uses serif headlines and shows the slogan "Lost. Found. Back to You." on the home page, above the question "What did you lose?" and the search box.
4. The home page also shows shortcuts by category, the Recently Published Reports (FR24), BackToYou in numbers (items back with their owners, recovery rate, and active reports), and the steps that follow a report.
5. The report list shows reports with a photo as cards and reports without a photo as rows (FR06).
6. The footer shows the names of the team: Sara Ruiz and Isabel Acevedo Acosta.
7. The system keeps every function of each view unchanged.

### Acceptance Criteria

- Given each main view, when it is displayed, then it follows the editorial proposal chosen by the team.
- Given the redesigned views, when they are used, then every function, form field, and action of the previous version is still available.
- Given the home page, when it is displayed, then the header shows the date, the centered logo, and the navigation between thin lines; the other pages show a compact header.
- Given the home page, when it is displayed, then the slogan "Lost. Found. Back to You." is visible.
- Given any page, when the footer is displayed, then it shows the names of the team members.
- Given a redesigned view, when it is displayed at 360 px, then it meets the layout rules of NFR27.
- Given the automated tests, when they are run after the redesign, then all of them pass.

### Postconditions

- The main views share a single editorial visual identity.

---

## Additional Requirements for Sprint 4 (FR39–FR45)

The following functional requirements were added to the backlog for the fourth delivery. They cover gaps found in the application at the end of Sprint 3: account recovery, two-way communication between users, help to find matching reports, better search, reports from the community about published content, auditing of moderation, and the cleanup of old reports.

## FR39 — Password Recovery and Change

**Description:** As a user, I want to recover my password through my institutional email and change it from my account, so that I do not lose access to BackToYou if I forget it.

| Attribute | Value |
|-----------|-------|
| **Priority** | Must |
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

### Preconditions

- The user has a registered account with an institutional email address.
- The application can send emails (FR15).

### Main Flow

1. On the login page, the user selects **Forgot your password?**
2. The user enters their institutional email address.
3. The system shows a neutral confirmation message and, if the account exists, sends an email with a single-use link that expires after 24 hours.
4. The user opens the link and enters a new password twice.
5. The system saves the new password, explains that the link no longer works, and offers to log in.
6. A logged-in user can also open **Change password** from My Reports or the footer, enter the current password and the new one twice, and save the change.

### Acceptance Criteria

- Given the login page, when the user selects "Forgot your password?" and enters a registered institutional email, then the system sends an email with a single-use link to set a new password.
- Given an email that is not registered, when it is entered in the recovery form, then the system shows the same confirmation message used for registered emails, without revealing whether the account exists.
- Given a recovery link, when it has already been used or has expired, then the system rejects it and offers to request a new one.
- Given a logged-in user, when they enter their current password and a new valid password twice, then the system updates the password and keeps the session open.
- Given a logged-in user, when the current password is wrong or the new passwords do not match, then the system does not change the password and shows a clear error.
- Given an inactive account, when a password recovery is requested for it, then the system sends no email, and the account still cannot log in.

### Postconditions

- The user can access the account with the new password.
- The previous password and the used recovery link no longer work.

---

## FR40 — Reply to Contact Messages

**Description:** As a report creator, I want to reply inside BackToYou to the people who contact me about my report, so that we can agree on how to return the item without leaving the application.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 4 |
| **Status** | Pending |
| **Responsible** | Isabel Acevedo Acosta |

> Today FR08 works in one direction: the creator reads the messages in the report details (FR18), but can only answer outside the application.

### Preconditions

- The user is authenticated.
- Another user sent a message about the user's Active report (FR08).

### Main Flow

1. The report creator opens the report details and sees the messages received.
2. The creator selects a message and writes a reply.
3. The system saves the reply in the same conversation and notifies the other participant by email.
4. The other participant opens the conversation from the report details and can reply.
5. Both participants see the full conversation in chronological order.

### Acceptance Criteria

- Given a message received about a report, when the creator writes a reply, then the system saves it in the same conversation and the sender can read it.
- Given a conversation, when either participant opens it, then the messages are shown in chronological order with their date.
- Given a new reply, when it is saved, then the system notifies the other participant by email (FR15).
- Given a reply from the report creator, when the other participant reads it, then the creator appears only as "BackToYou community member" (NFR34).
- Given a conversation between two users, when a third user tries to open it, then the system denies access.
- Given a report marked as Recovered, when a participant opens the conversation, then the previous messages are still visible and new replies are disabled.

### Postconditions

- Both participants can coordinate the return of the item inside BackToYou.
- The identity of the report creator remains protected.

---

## FR41 — Lost and Found Match Suggestions

**Description:** As a user who lost an item, I want BackToYou to suggest found reports that may match mine, so that I can find my item without reviewing every report.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 4 |
| **Status** | Pending |
| **Responsible** | Isabel Acevedo Acosta |

### Preconditions

- The user has an Active Lost report.

### Main Flow

1. The creator opens the details of their Active Lost report.
2. The system looks for Active Found reports with the same category and an event date within 15 days after the loss.
3. The system displays up to five suggestions, most recent first.
4. The user opens a suggestion and, if it is their item, contacts its creator (FR08).
5. When an Administrator approves a Found report, the system emails the creators of the matching Active Lost reports.

### Acceptance Criteria

- Given an Active Lost report, when its creator opens it, then the system shows up to five Active Found reports with the same category and an event date within 15 days after the loss, most recent first.
- Given a Found report, when an Administrator approves it, then the creators of matching Active Lost reports receive an email about the possible match.
- Given a Lost report with no matches, when its creator opens it, then the system shows a message saying there are no suggestions yet.
- Given a suggested report, when the user opens it, then they can contact its creator (FR08).
- Given a report that is Pending Review, Rejected, or Recovered, when matches are calculated, then it is never suggested.
- Given a Lost report, when a user who is not its creator views it, then the suggestions are not shown.

### Postconditions

- Users with Lost reports learn about possible matches without searching manually.
- No report is modified by the suggestions.

---

## FR42 — Advanced Search Filters and Sorting

**Description:** As a user, I want to filter reports by date range and location and choose their order, so that I can find a specific item faster.

| Attribute | Value |
|-----------|-------|
| **Priority** | Should |
| **Sprint** | Sprint 4 |
| **Status** | Pending |
| **Responsible** | Isabel Acevedo Acosta |

> FR07 searches by text, category, and report type. FR42 adds the filters that are still missing.

### Preconditions

- The report list is available (FR06).

### Main Flow

1. The user opens the report list.
2. The user enters a date range, a location, or both, and chooses an order.
3. The system combines these filters with the text search, category, and type (FR07).
4. The system displays the matching reports in the selected order.
5. The user can clear all filters with one action.

### Acceptance Criteria

- Given the report list, when the user enters a start date and an end date, then only reports whose event date is within that range are shown.
- Given the report list, when the user enters a location, then only reports whose location contains that text are shown, regardless of uppercase or lowercase letters.
- Given the report list, when the user selects "Newest first" or "Oldest first", then the reports are sorted by event date in that order.
- Given several filters, when they are applied together with the text search, category, and type, then the system shows only the reports that meet all of them.
- Given an end date earlier than the start date, when the filter is applied, then the system shows a clear error and does not filter.
- Given applied filters, when the user moves to another page of results (NFR33), then the filters are kept.
- Given applied filters, when the user selects "Clear filters", then the full list is shown again.

### Postconditions

- The list shows only the reports that meet the selected filters.

---

## FR43 — Flag Inappropriate Reports

**Description:** As a user, I want to warn administrators about a published report that is false, offensive, or contains personal data, so that BackToYou stays reliable and safe.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 4 |
| **Status** | Done |
| **Responsible** | Sara Ruiz |

> Today reports are moderated only before they are published (FR10). FR43 lets the community warn about problems after publication.

### Preconditions

- The user is authenticated.
- The report is Active and belongs to another user.

### Main Flow

1. The user opens the report details and selects **Flag report**.
2. The user chooses a reason: false information, offensive content, personal data, or other, and can add optional details.
3. The system saves the flag and confirms that it was sent.
4. The Administrator opens **Flagged Reports** in the administration panel, which shows how many reports are waiting, and reviews each report with its reasons. The reports with the most flags come first.
5. The Administrator dismisses the flags, and the report stays public, or, after a confirmation, removes the report from public view: the report changes to Rejected, and its creator receives an email with the reasons, without knowing who flagged it.

### Acceptance Criteria

- Given an Active report from another user, when a logged-in user flags it and chooses a reason, then the system saves the flag and confirms that it was sent.
- Given a report the user already flagged, when they try to flag it again, then the system does not create a duplicate flag.
- Given the user's own report, when they view it, then the flag option is not available.
- Given flagged reports, when an Administrator opens the administration panel, then they see the list of flagged reports with the number of flags and their reasons.
- Given a flagged report, when an Administrator reviews it, then they can dismiss the flags or remove the report from public view.
- Given a flagged report, when other users view it, then they cannot see who flagged it.
- Given a report removed from public view, when its creator is notified, then the email includes the reasons but not who flagged it.

### Postconditions

- Administrators can act on problems in published reports.
- The identity of the user who flagged a report is not shown to other users.

---

## FR44 — Moderation Activity Log

**Description:** As an Administrator, I want to see a history of every moderation action, so that the team can audit who approved, rejected, edited, or removed each report.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 4 |
| **Status** | In progress |
| **Responsible** | Sara Ruiz |

> FR44 completes DR06, which today stores only the latest moderation decision of each report.

### Preconditions

- The user is authenticated as an active Administrator.

### Main Flow

1. When an Administrator approves, rejects, edits, or removes a pending report (FR10, FR21), or dismisses the flags of a report or removes it from public view (FR43), the system records the action.
2. Each entry stores the action, the Administrator, the date and time, the report title, and its details: the fields that changed in an edit, or the reasons of the flags.
3. The Administrator opens **Activity Log** from the administration panel or the Administration menu.
4. The system lists the entries from most recent to oldest, 50 per page, with the time in Colombia.
5. The Administrator can filter the entries by Administrator or by action type.

### Acceptance Criteria

- Given a report, when an Administrator approves, rejects, edits, or removes it, then the system records the action, the Administrator, the date and time, and the report title.
- Given the administration panel, when an Administrator opens the activity log, then the actions are listed from most recent to oldest.
- Given the activity log, when an Administrator filters by Administrator or by action type, then only the matching entries are shown.
- Given a removed report, when the log is consulted, then its entry is still visible with the report title.
- Given a Regular User, when they try to open the activity log, then the system denies access.
- Given a log entry, when anyone tries to edit or delete it from the application, then the system does not allow it.
- Given the Django administration site, when an Administrator opens the log there, then they can read it but cannot add, change, or delete entries.
- Given an edit saved without changes, when the Administrator saves it, then no entry is recorded.

### Postconditions

- Every moderation action can be audited.
- Log entries cannot be changed from the application.

---

## FR45 — Report Expiration and Renewal

**Description:** As a report creator, I want to be reminded when my report has been active for a long time, so that the public list only shows items that are still lost or waiting for their owner.

| Attribute | Value |
|-----------|-------|
| **Priority** | Could |
| **Sprint** | Sprint 4 |
| **Status** | Pending |
| **Responsible** | Isabel Acevedo Acosta |

> FR45 adds a new report status: **Expired**.

### Preconditions

- The report is Active.
- The application can send emails (FR15).

### Main Flow

1. Once a day, the system checks the Active reports.
2. When a report reaches 30 days since it was published or last renewed, the system emails its creator a reminder to renew it or mark it as recovered (FR13).
3. If the creator renews it, the report stays Active for another 30 days.
4. If 7 days pass after the reminder without any action, the system changes the report status to Expired and removes it from the public list.
5. The creator can renew an Expired report from My Reports (FR16).

### Acceptance Criteria

- Given an Active report, when 30 days have passed since it was published or last renewed, then the system sends its creator an email asking them to renew it or mark it as recovered.
- Given the reminder, when the creator renews the report, then it stays Active for another 30 days.
- Given a reminder that was sent, when 7 days pass without any action from the creator, then the system changes the report status to Expired and removes it from the public list.
- Given an Expired report, when its creator opens My Reports, then they see it with the Expired status and can renew it.
- Given the expiration process, when it runs more than once on the same day, then it does not send duplicate reminders.

### Postconditions

- The public list shows only current reports.
- Expired reports are kept and can be renewed by their creators.

---

## 2.2 Usability Requirements

Usability requirements define measurable criteria related to the effectiveness, efficiency, accessibility, and consistency of the BackToYou user experience.

| ID | Usability Requirement | Status |
|----|-----------------------|--------|
| **UR01** | A first-time user shall be able to complete the registration process in three steps or fewer and within two minutes, without external assistance. | Implemented · pending usability test |
| **UR02** | The system shall return search results within three seconds for at least 95% of search requests under normal operating conditions. | Implemented · pending measurement |
| **UR03** | A first-time user shall be able to create a lost or found item report, including an image, within five minutes and without external guidance. The optional AI description (FR22) helps reduce this time. | Implemented · pending usability test |
| **UR04** | The user interface shall remain legible and fully functional on devices with screen widths between 360 pixels and 1920 pixels. | Met · verified at 360, 768, and 1440 px (NFR27) |
| **UR05** | At least 90% of users participating in a usability test shall correctly identify whether a report has Pending Review, Active, Recovered, or Rejected status without additional explanation. | Implemented · each status has its own label color and shape (NFR32); usability test pending |
| **UR06** | The visual identity of the application, including colors, typography, terminology, and logo usage, shall remain consistent with the **BackToYou brand manual** across all application pages, as verified through a design compliance checklist. | Partially met · palette, typography, logo, editorial design, and category icons applied (NFR28–NFR30, NFR37, NFR38); design compliance checklist pending |
| **UR07** | When a user opens a page they cannot access or that does not exist, the system shall return them to the previous page with a short, clear notice, instead of showing a technical error page. | Met (NFR31) |

> **UR06 changed:** it previously referred to EAFIT's institutional branding guidelines. The team created its own identity for BackToYou (Salvia + Ciruela), so the reference is now the BackToYou brand manual.

---

## 2.3 Logical Database Requirements

Logical database requirements define the information that BackToYou must store, the relationships between its data entities, the integrity constraints that must be enforced, and the required data-retention conditions.

| ID | Logical Database Requirement | Status |
|----|------------------------------|--------|
| **DR01** | The system shall store a record for each user containing the user's full name, institutional email address, assigned role, account status, password hash, and registration date. The institutional email address shall be unique, regardless of uppercase or lowercase letters, and shall also be used as the username. | Met |
| **DR02** | The system shall store a record for each item report containing its type, title, description, category, event date, location, status, creation date, last update date, reporting user reference, optional image reference, moderation data (responsible Administrator and date), and recovery date. | Met |
| **DR03** | The system shall allow one image per report, optional for Lost reports and required when a Found report is created, stored as a file whose reference is saved in the report record, so that the image can be retrieved through its report. Only JPG, JPEG, and PNG images of up to 5 MB are accepted. | Met |
| **DR04** | The system shall enforce referential integrity: every item report shall belong to an existing registered user and an existing category. Deleting a user deletes their reports, and a category cannot be deleted while reports use it. | Met |
| **DR05** | The system shall retain report records for at least six months after the report status changes to Recovered to support report history and auditing. The recovery date is stored in the report record. | Partially met · see note |
| **DR06** | The system shall store, for every moderation decision (approve or reject), the Administrator responsible and the date and time when it occurred. | Partially met · only the latest decision is stored in the report; edits and removals by Administrators (FR21) are not recorded · completed by FR44 (Sprint 4) |
| **DR07** | The system shall store each contact message with its report, its sender, its text, and its sending date. Messages are deleted together with their report. | Met |
| **DR08** | The system shall store each item category with a name that is unique, regardless of uppercase or lowercase letters. | Met |
| **DR09** | The system shall store, for each user account, the Administrator who last changed its role and the date, and the Administrator who last changed its status (active or inactive) and the date. | Met |

> **Note on DR05:** the application never deletes reports automatically, and it stores the recovery date. However, FR12 allows the creator to delete a report at any time, including a recovered one, which goes against keeping it for six months. The team must choose: block the deletion of recovered reports during the retention period, or change DR05 so that the six months apply only while the creator does not delete the report.

--

# 3. Video: https://youtube.com/shorts/5a6KuVR2oSk?si=5mBWBiR6h1VZ00LX 

# 4. Project Management

## 4.1 GitHub Project

The BackToYou project tasks and requirements are managed through GitHub Projects.

**GitHub Project:** https://github.com/users/Saritaruiz/projects/5

Each requirement in this document (FR01–FR26, NFR27–NFR38, and FR39–FR45) is tracked as one issue in the project, with the same ID and name, a label for its sprint, and a status (Todo, In Progress, or Done). The [requirements page](https://github.com/Saritaruiz/BackToYou/wiki/requirements) links each requirement to its issue.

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

## 4.2 Weekly Meetings

The weekly meeting records are on the [Weekly Meetings](https://github.com/Saritaruiz/BackToYou/wiki/Weekly-Meetings) page. In each meeting, every team member answers:

1. What did you do last week?
2. What are you going to do this week?
3. Are there any obstacles?

<img width="1600" height="915" alt="image" src="https://github.com/user-attachments/assets/11a9935f-5a29-466f-9c4f-0ed66770bbac" />
<img width="1600" height="902" alt="image" src="https://github.com/user-attachments/assets/5efef713-e0c3-4bbf-8ed8-b1b6d5b2314c" />

## 4.3 Sprint Retrospective

At the end of each sprint, the team answers:

### Continue Doing

Best practices that should continue.

### Start Doing

Process improvements that should be introduced.

### Stop Doing

Practices, bottlenecks, or problems that should be eliminated.

## 4.4 Class Activities

Class activities are documented on the [Activities](https://github.com/Saritaruiz/BackToYou/wiki/BackToYou-%E2%80%90-Activities) page.
