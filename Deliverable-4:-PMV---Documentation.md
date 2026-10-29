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
Amazon Web Services (AWS)

**Deployment URL:**  
[Insert deployment URL]

**Deployment Evidence:**  

[Insert screenshot of BackToYou running on AWS]

**Deployment Limitations:**  

The current AWS deployment was created primarily for academic demonstration and MVP validation purposes. Although the application can be accessed and tested by end users, the current deployment has not been designed for large-scale production traffic or high availability. Additional infrastructure, monitoring, scalability mechanisms, security hardening, and backup strategies would be required before deploying BackToYou as a university-wide production service.