> **Historical record.** This page shows the project at the time of this delivery, and it uses RF, the earlier prefix of FR. Since then, the AI description moved from Hugging Face to Ollama and the Google Gemini API, and the slogan became *Lost. Found. Back to You.* The current state is in the [specification](https://github.com/Saritaruiz/BackToYou/wiki/Deliverable-1:-Project-definition-and-Software-Requirements-Specification) and in [Deliverable 4](https://github.com/Saritaruiz/BackToYou/wiki/Deliverable-4:-PMV---Documentation).

# Deliverable 3 — MVP

> **Lost. Found. BackToYou.**
> Plataforma de objetos perdidos y encontrados de la comunidad EAFIT.

| | |
|---|---|
| **Equipo** | Sara Ruiz · Isabel Acevedo Acosta |
| **Curso** | Proyecto Integrador 1 · Universidad EAFIT |
| **Repositorio** | https://github.com/Saritaruiz/BackToYou |

## Contenido

1. [Architecture & Data](#1-architecture--data)
2. [Corporate Identity](#2-corporate-identity)
3. [Repository](#3-repository)
4. [Video](#4-video)

---

## 1. Architecture & Data

### 1.1 Deployment View

Deployment diagram showing the system nodes, execution environments, artifacts, and how they interact.
```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "14px", "primaryTextColor": "#1C2621", "lineColor": "#8A9B90", "edgeLabelBackground": "#E6EDE8"}, "flowchart": {"nodeSpacing": 40, "rankSpacing": 60, "padding": 14}}}%%
flowchart TB
    subgraph pc["«device» Client PC / Laptop"]
        pcBrowser["«execution environment»<br/>Web Browser<br/>Windows / macOS"]
    end

    subgraph mobile["«device» Client Mobile"]
        mobileBrowser["«execution environment»<br/>Mobile Web Browser<br/>Android / iOS"]
    end

    fonts["«external service»<br/>Google Fonts"]

    subgraph workstation["«device» Local Development Workstation"]
        subgraph runtime["«execution environment» Python 3.12 + Django 6.0.7 · Django Development Server"]
            project["«artifact»<br/>BackToYou Django Project<br/><br/>backtoyou/<br/>accounts/<br/>reports/<br/>templates/<br/>static/<br/>requirements.txt"]
            email["Console Email Backend"]
        end

        database[("«database»<br/>SQLite · local.sqlite3<br/><br/>User<br/>Category<br/>ItemReport<br/>ContactMessage")]
        media["«artifact»<br/>Media Storage<br/>media_local/reports/<br/><br/>Uploaded report images"]
    end

    huggingFace["«external service»<br/>Hugging Face<br/>Inference Providers"]

    pcBrowser -->|HTTP| project
    mobileBrowser -->|HTTP| project
    pcBrowser -.->|HTTPS| fonts
    mobileBrowser -.->|HTTPS| fonts
    project -->|reads / writes| database
    project -->|stores images| media
    project -.->|"HTTPS Inference API (reports · RF22)"| huggingFace

    classDef client fill:#EDF3EE,stroke:#647C6E,stroke-width:1.5px,color:#1C2621
    classDef app fill:#F6EFF3,stroke:#56425C,stroke-width:2px,color:#2B1F2A
    classDef storage fill:#FAFAFA,stroke:#9AA39E,stroke-width:1.5px,color:#2B3B33
    classDef external fill:#FFF7E6,stroke:#B8904A,stroke-width:2px,color:#3D2E12

    class pcBrowser,mobileBrowser client
    class project,email app
    class database,media storage
    class fonts,huggingFace external

    style pc fill:#F5F8F5,stroke:#A3B5A9,color:#1C2621
    style mobile fill:#F5F8F5,stroke:#A3B5A9,color:#1C2621
    style workstation fill:#EFF3FC,stroke:#A3B4EA,stroke-width:1.5px,color:#1C2621
    style runtime fill:#FDF5FC,stroke:#C99AC4,color:#1C2621
```


**Versión anterior (Deliverable 2)**

<img width="1190" height="802" alt="Deployment diagram Deliverable 2" src="https://github.com/user-attachments/assets/a7d2f11a-e1cd-467b-800d-11ac6e985a24" />

### 1.2 Component Diagram

Component diagram showing the software modules, interfaces, and dependencies.

```mermaid
flowchart LR
    subgraph APP["BackToYou Django Application"]

        subgraph REPORTS["«Django app» reports"]

            subgraph R_AI["Creation / AI Interfaces"]
                submissionConfirmation["submissionConfirmation<br/>RF17"]
                aiDescription["aiDescription<br/>RF22"]
                descriptionMethod["descriptionMethod<br/>RF23"]
            end

            subgraph R_PUBLIC["Public Interfaces"]
                searchReports["searchReports<br/>RF07"]
                browseReports["browseReports<br/>RF06"]
                reportDetail["reportDetail<br/>RF18"]
                recentReportsFeed["recentReportsFeed<br/>RF24"]
            end

            subgraph R_OWNER["Authenticated / Owner Interfaces"]
                editReport["editReport<br/>RF11"]
                deleteReport["deleteReport<br/>RF12"]
                markRecovered["markRecovered<br/>RF13"]
                myReports["myReports<br/>RF16"]
            end

            subgraph R_AUTH["Authenticated Interfaces"]
                createFound["createFound<br/>RF04"]
                createLost["createLost<br/>RF03"]
                uploadImage["uploadImage<br/>RF05"]
                contactReporter["contactReporter<br/>RF08"]
            end

            subgraph R_ADMIN["Administrator Interfaces"]
                manageCategories["manageCategories<br/>RF14"]
                lostStatistics["lostStatistics<br/>RF25"]
                editDeletePending["editDeletePending<br/>RF21*"]
                moderateReports["moderateReports<br/>RF10"]
            end

            subgraph R_SERVICES["Internal Services"]
                ai_description_py["ai_description.py"]
                querysets_py["querysets.py"]
                statistics_py["statistics.py"]
                email_notifications_py["email_notifications.py<br/>RF15"]
            end
        end

        subgraph ACCOUNTS["«Django app» accounts"]

            subgraph A_ADMIN["Administrator Interfaces"]
                manageAdministrators["manageAdministrators<br/>RF20"]
                administrationPanel["administrationPanel<br/>RF09"]
                manageUsers["manageUsers<br/>RF19"]
                administratorRequired["administratorRequired"]
            end

            subgraph A_INTERNAL["Internal"]
                roles_py["roles.py"]
                userModel["User model"]
            end

            subgraph A_PUBLIC["Public Interfaces"]
                register["register<br/>RF01"]
                login["login<br/>RF02"]
                logout["logout<br/>RF02"]
            end
        end
    end

    HF["«External System»<br/>Hugging Face<br/>Inference Providers"]

    aiDescription -.->|HTTPS Inference API| HF
    aiDescription -.->|uses| ai_description_py
    recentReportsFeed -.->|uses| querysets_py
    lostStatistics -.->|uses| statistics_py
    contactReporter -->|triggers| email_notifications_py
    moderateReports -.->|triggers| email_notifications_py
    moderateReports -.->|requires administrator authorization| administratorRequired
```

**Versión anterior (Deliverable 2)**

<img width="917" height="1063" alt="Component diagram Deliverable 2" src="https://github.com/user-attachments/assets/651a780d-d077-4188-abe4-ff9fd653363b" />

### 1.3 Data Model

Relational data model showing the main entities, attributes, keys, and relationships.

```mermaid
erDiagram
    USER ||--o{ ITEM_REPORT : "creates"
    USER ||--o{ ITEM_REPORT : "moderates"
    USER ||--o{ CONTACT_MESSAGE : "sends"
    USER ||--o{ USER : "changes role of"
    USER ||--o{ USER : "changes status of"
    CATEGORY ||--o{ ITEM_REPORT : "classifies"
    ITEM_REPORT ||--o{ CONTACT_MESSAGE : "receives"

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
```

---

## 2. Corporate Identity

### 2.1 Brand Identity

BackToYou brand identity elements: logo, slogan, and color palette.

#### Logo

<img width="600" alt="Logo BackToYou horizontal" src="https://raw.githubusercontent.com/Saritaruiz/BackToYou/Sara/static/images/logo-backtoyou-horizontal.png" />

<img width="200" alt="Monograma BTY" src="https://raw.githubusercontent.com/Saritaruiz/BackToYou/Sara/static/images/logo-bty.png" />

El logo combina el monograma **BTY** con el nombre **BackToYou**. Las letras van en Ciruela, y la **Y** en Salvia termina en una hoja que representa el regreso del objeto a su dueño. El monograma solo se usa como ícono y favicon de la aplicación.

#### Slogan

> ## Lost. Found. BackToYou.

Resume el recorrido de cada objeto en tres pasos: se pierde, alguien lo encuentra y vuelve a su dueño. Termina con el nombre de la marca, así el slogan y el nombre se refuerzan entre sí.

#### Color Palette — Salvia + Ciruela

<img width="1200" height="1040" alt="Paleta BackToYou" src="https://github.com/user-attachments/assets/ed5a411c-cd92-482a-9908-983f7f3021a6" />

La base es **Salvia**, un verde grisáceo en 8 tonos que transmite calma y confianza. **Ciruela** es el acento: aparece poco, en los detalles que queremos destacar.

**Base · Salvia**

| Color | Hex | Uso en la aplicación |
|-------|-----|----------------------|
| Salvia 900 | `#1C2621` | Texto y títulos |
| Salvia 800 | `#2B3B33` | Botones principales |
| Salvia 700 | `#3F564A` | Íconos y mensajes de éxito |
| Salvia 500 | `#647C6E` | Texto secundario |
| Salvia 300 | `#A3B5A9` | Bordes fuertes |
| Salvia 200 | `#CDD9D0` | Bordes y divisores |
| Salvia 100 | `#E6EDE8` | Botones suaves y fondos secundarios |
| Salvia 50 | `#F5F8F5` | Fondo de la página |

**Acento · Ciruela**

| Color | Hex | Uso en la aplicación |
|-------|-----|----------------------|
| Ciruela 500 | `#56425C` | Logo, enlaces, botones secundarios y acciones de peligro (eliminar, rechazar, desactivar) |
| Ciruela 300 | `#B2A3B6` | Acento sobre fondos oscuros |
| Ciruela 200 | `#D8CEDA` | Borde de las etiquetas |
| Ciruela 100 | `#EDE7EE` | Etiquetas de rol y estado, fondo de los mensajes de error |

**Proporción de uso**

- **70 %** Salvia claro (50–200): fondos y superficies
- **20 %** Salvia oscuro (500–900): texto y botones principales
- **10 %** Ciruela: acentos

> Las acciones de peligro van en ciruela relleno y los botones secundarios en ciruela de contorno, así se distinguen sin usar rojo. Todo el texto cumple el contraste WCAG AA.

---

## 3. Repository

### 3.1 GitHub Repository

Repository link and evidence of contributions from each team member.

**Repositorio:** https://github.com/Saritaruiz/BackToYou

---

## 4. Video

### 4.1 MVP Video

Video including: project pitch, requirements addressed, functional progress, and MVP demonstration.

**Enlace al video:** https://youtu.be/1qRtoWtuq_Q
