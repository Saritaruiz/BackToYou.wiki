# Welcome to BackToYou Project.

# Activities

This page contains the main activities completed during the definition and planning of the BackToYou project.

# 1 Working Team

| Team Member | Role |
|-------------|------|
| Sara Ruiz | Project team member |
| Isabel Acevedo Acosta | Project team member |

## 2. Product Vision Board

The Product Vision Board defines the vision, target group, user needs, product characteristics, and business goals of BackToYou.

<img
  width="1920"
  height="1080"
  alt="BackToYou Product Vision Board"
  src="https://github.com/user-attachments/assets/cfa4f45d-d8fa-4af8-8efc-38e0c1dc6e3d"
/>

## 3. Requirements Prioritization — MoSCoW

The functional requirements were prioritised using the **MoSCoW method**.

| Priority | Description |
|----------|-------------|
| **Must** | Essential requirements required for the core operation of the application. |
| **Should** | Important requirements that provide significant value but may be implemented after the essential functionality. |
| **Could** | Desirable requirements that provide additional value but are not essential for the first operational version. |
| **Won't for now** | Requirements intentionally deferred to a future release. |

| ID | Functionality / Characteristic | Priority | Sprint |
|----|--------------------------------|----------|--------|
| FR01 | Register a user using an institutional email address. | Must | Sprint 1 |
| FR02 | Log in with a registered account. | Must | Sprint 1 |
| FR03 | Create a lost item report. | Must | Sprint 1 |
| FR04 | Create a found item report. | Must | Sprint 1 |
| FR05 | Upload an image of a reported item. | Must | Sprint 1 |
| FR06 | Browse active lost and found reports. | Must | Sprint 1 |
| FR07 | Search reports by keyword, category, or location. | Must | Sprint 1 |
| FR08 | Contact the creator of a report. | Must | Sprint 1 |
| FR09 | Access the administration panel. | Must | Sprint 1 |
| FR10 | Moderate submitted reports. | Must | Sprint 1 |
| FR11 | Edit an existing report. | Should | Sprint 2 |
| FR12 | Delete an existing report. | Should | Sprint 2 |
| FR13 | Mark an item as recovered. | Should | Sprint 2 |
| FR14 | Manage item categories. | Should | Sprint 2 |
| FR15 | Send email notifications about relevant report activity. | Should | Sprint 2 |
| FR16 | View the history of reports created by a user. | Should | Sprint 2 |
| FR17 | Display confirmation after submitting a report. | Should | Sprint 2 |
| FR18 | View the complete details of a report. | Should | Sprint 2 |
| FR19 | Manage registered user accounts. | Could | Sprint 3 |
| FR20 | Manage administrator accounts and privileges. | Could | Sprint 3 |


The complete prioritization table is included in the Deliverable 1 page.

## 4. Requirements Specification

The following requirements were written using the requirements specification structure presented in class.

| ID | Requirement | Priority |
|----|-------------|----------|
| FR01 | The web application shall allow a university community member to register using an authorised institutional email address. | Must |
| FR02 | The web application shall allow a registered user to log in using valid credentials. | Must |
| FR03 | When an authenticated user submits the required information for a lost item, the system shall create a lost item report with Pending Review status. | Must |
| FR04 | When an authenticated user submits the required information for a found item, the system shall create a found item report with Pending Review status. | Must |
| FR05 | While creating or editing a report, the system shall allow the user to attach a valid image file to the report. | Must |
| FR06 | While a user is viewing the reports section, the system shall display all active lost and found reports. | Must |
| FR07 | When a user enters a keyword, category, or location, the system shall display the reports that match the specified search criteria. | Must |
| FR08 | While viewing an active report created by another user, the system shall allow the user to initiate contact with the report creator. | Must |
| FR09 | When an authenticated user has the Administrator role, the system shall grant access to the administration panel. | Must |
| FR10 | While an administrator is reviewing a submitted report, the system shall allow the administrator to approve, reject, or remove the report. | Must |
| FR11 | When the authenticated user is the creator of a report, the system should allow the user to edit that report. | Should |
| FR12 | When the authenticated user is the creator of a report, the system should allow the user to delete that report after confirmation. | Should |
| FR13 | When the creator confirms that an item has been recovered, the system should change the report status from Active to Recovered. | Should |
| FR14 | While using the administration panel, the system should allow an administrator to create, edit, or remove item categories. | Should |
| FR15 | After relevant activity occurs on a user's report, the system should send an email notification to the affected user. | Should |
| FR16 | While an authenticated user is viewing the My Reports section, the system should display the reports previously created by that user. | Should |
| FR17 | After a report is successfully submitted, the system should display a confirmation message to the user. | Should |
| FR18 | When a user selects an available report, the system should display its title, description, category, date, location, image, type, and status. | Should |
| FR19 | While using the user management section, the system could allow an administrator to view, activate, or deactivate registered user accounts. | Could |
| FR20 | While using the administrator management section, the system could allow an authorised administrator to grant or revoke administrator privileges. | Could |

The full specification of each requirement, including its preconditions, main flow, acceptance criteria, and postconditions, is available on the Deliverable 1 page.