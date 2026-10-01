# Deliverable 3: MVP — BackToYou

> **Lost. Found. BackToYou.**
> Plataforma de objetos perdidos y encontrados de la comunidad EAFIT.

| | |
|---|---|
| **Equipo** | Sara Ruiz · Isabel Acevedo Acosta |
| **Curso** | Proyecto Integrador 1 · Universidad EAFIT |
| **Repositorio** | https://github.com/Saritaruiz/BackToYou |

## Contenido

1. [Arquitectura y datos](#1-arquitectura-y-datos)

   - [1.1 Vista de despliegue]
<img width="1190" height="802" alt="image" src="https://github.com/user-attachments/assets/a7d2f11a-e1cd-467b-800d-11ac6e985a24" />

   - [1.2 Diagrama de componentes]
<img width="917" height="1063" alt="image" src="https://github.com/user-attachments/assets/651a780d-d077-4188-abe4-ff9fd653363b" />
   
- [1.3 Modelo de datos]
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


2. [Imagen corporativa]
### Logo

> **Pendiente.** El logo definitivo está en proceso de diseño. Por ahora la aplicación
> usamos un monograma provisional

### Slogan
> # Lost. Found. BackToYou.
Resume el recorrido de cada objeto en tres pasos: se pierde, alguien lo encuentra y vuelve
a su dueño. Termina con el nombre de la marca, así el slogan y el nombre se refuerzan entre sí.

### Paleta de colores — Salvia + Ciruela
<img width="1200" height="1040" alt="Paleta-BackToYou" src="https://github.com/user-attachments/assets/ed5a411c-cd92-482a-9908-983f7f3021a6" />

La base es **Salvia**, un verde grisáceo en 8 tonos que transmite calma y confianza.
**Ciruela** es el acento: aparece poco, en los detalles que queremos destacar.

#### Base · Salvia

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

#### Acento · Ciruela

| Color | Hex | Uso en la aplicación |
|-------|-----|----------------------|
| Ciruela 500 | `#56425C` | Logo, enlaces, botones secundarios y acciones de peligro (eliminar, rechazar, desactivar) |
| Ciruela 300 | `#B2A3B6` | Acento sobre fondos oscuros |
| Ciruela 200 | `#D8CEDA` | Borde de las etiquetas |
| Ciruela 100 | `#EDE7EE` | Etiquetas de rol y estado, fondo de los mensajes de error |

#### Proporción de uso

- **70 %** Salvia claro (50–200): fondos y superficies
- **20 %** Salvia oscuro (500–900): texto y botones principales
- **10 %** Ciruela: acentos

> Las acciones de peligro van en ciruela relleno y los botones secundarios en ciruela de
> contorno, así se distinguen sin usar rojo. Todo el texto cumple el contraste WCAG AA.

3. [Repositorio]
https://github.com/Saritaruiz/BackToYou.git

4. [Video]
URL: 

5. [Gestión del proyecto]
   - [5.1 Reuniones semanales]

   - [5.2 Retrospectiva](#53-retrospectiva)
