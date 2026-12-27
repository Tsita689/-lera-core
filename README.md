# LERA CORE | Enterprise Software Development

![Status](https://img.shields.io/badge/Status-In_Development-orange)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Frappe](https://img.shields.io/badge/Frappe-0089FF)
![ERPNext](https://img.shields.io/badge/ERPNext-2490EF)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Project Overview

LERA CORE is a custom enterprise software application
developed for LERA GOLD using the Frappe Framework,
ERPNext and HRMS.

The project extends existing enterprise resource planning
capabilities through custom application development,
internal communication tools, recruitment workflows,
executive scheduling and secure document management.

The objective is to centralise business operations,
improve administrative efficiency and provide secure
access to organisational information.

## Project Information

| Detail | Information |
|---|---|
| Developer | Tšita Makhele |
| Organisation | LERA GOLD |
| Role | Enterprise Software Developer |
| Project Type | Custom ERP Application |
| Framework | Frappe Framework |
| ERP Platform | ERPNext |
| Database | MariaDB |
| Environment | Docker and Ubuntu |
| Year | 2026 |
| Status | In Development |

## Application Showcase

### Customised ERPNext Desktop

![LERA CORE Desktop](desktop.JPG)

*Customised enterprise workspace featuring integrated
business applications, internal communication,
scheduling and recruitment functionality.*

---
## System Architecture

```mermaid
flowchart TD
    A[Employees and Administrators] --> B[Frappe Desk]
    B --> C[LERA CORE Application]
    B --> D[ERPNext and HRMS]

    C --> E[Internal Messaging]
    C --> F[Executive Scheduling]
    C --> G[Recruitment Management]
    C --> H[Document Management]

    E --> I[Application Permission Layer]
    F --> I
    G --> I
    H --> I

    I --> J[(MariaDB Database)]
    I --> K[Private Document Storage]
```

## Core Modules

### 1. Internal Messaging System

A custom internal communication application designed
to facilitate secure employee communication.

Implemented features:

- Private employee conversations.
- Group conversations.
- Searchable employee directory.
- Conversation membership management.
- Personalised conversation and sender names.
- Membership-based access control.
- Server-side permission validation.
- Database-level query restrictions.

**Development status:** Implemented and tested.

### 2. Executive Scheduling

Calendar and appointment management functionality
integrated with the Frappe Event system.

Features include:

- Personal employee calendars.
- Private appointment management.
- Executive appointment coordination.
- Event participant management.
- Permission-based event visibility.
- Restricted access to other employee schedules.

**Development status:** Configured and under integration.

### 3. Recruitment Management

Recruitment functionality extending the existing
ERPNext and HRMS capabilities.

Development areas include:

- Online job application workflows.
- Job applicant record management.
- Recruitment document handling.
- Integration with corporate recruitment pages.
- Administrative applicant review.
- Controlled access to applicant information.

**Development status:** Under development.

### 4. Secure Document Management

A custom private document storage solution designed
to protect recruitment-related documents.

Implemented security and integrity controls include:

- Private server-side document storage.
- Unique document identifiers.
- Document ownership verification.
- Permission-based document downloads.
- Server-side file validation.
- SHA-256 file integrity verification.
- Duplicate attachment prevention.
- Transaction-aware document storage.
- Rollback handling.
- Restricted filesystem permissions.

**Development status:** Implemented and tested in
the development environment.

## Security Engineering

Security is incorporated into the application through
multiple layers of validation and access control.

| Security Area | Implementation |
|---|---|
| Authentication | Frappe authentication |
| Authorisation | Role and membership-based permissions |
| Data Access | Server-side permission checks |
| Database Security | Permission-aware query restrictions |
| Document Access | Ownership and authorisation verification |
| File Integrity | SHA-256 integrity checks |
| Data Consistency | Database transactions and rollback handling |
| Private Storage | Restricted filesystem access |

These controls have been implemented as part of
development and functional testing. They do not
represent an independent security certification.

## Technology Stack

### Backend Development

- Python
- Frappe Framework
- ERPNext
- Frappe HRMS
- Server-side APIs

### Frontend Development

- JavaScript
- HTML5
- CSS3
- Frappe Desk
- Custom user interfaces

### Database Management

- MariaDB
- SQL
- Relational database design
- Database transactions
- Data integrity constraints
- Query-based access restrictions

### Infrastructure and Development Tools

- Docker
- Ubuntu Linux
- Windows Subsystem for Linux
- Git and GitHub
- Visual Studio Code
- Frappe Bench

## Development Responsibilities

My contributions to this project include:

- Custom application development.
- Enterprise software configuration.
- Backend business logic implementation.
- Database schema design.
- Custom DocType development.
- Application permission engineering.
- Secure document storage implementation.
- API development and integration.
- User interface customisation.
- Functional testing and debugging.
- Development environment management.

## Testing and Validation

Development testing has included:

- Authorised and unauthorised user access.
- Conversation membership restrictions.
- Document ownership verification.
- Duplicate document prevention.
- Database transaction rollback.
- File integrity verification.
- Private storage permission validation.
- Restricted document downloads.

## Skills Demonstrated

- Software Engineering
- Object-Oriented Programming
- Backend Development
- Enterprise Application Development
- Relational Database Management
- Application Security
- Business Process Automation
- API Integration
- Linux Administration
- Containerised Development
- Software Testing and Debugging

## Project Status

The application is undergoing continued development,
integration and deployment preparation.

## Developer

**Tšita Makhele**

Computer Science and Statistics background with
practical experience in enterprise software,
web development, databases and statistical analysis.

[GitHub Profile](https://github.com/Tsita689)

## Ownership and Confidentiality

This repository serves exclusively as a professional
portfolio documenting my development contributions.

LERA CORE is developed for LERA GOLD using the
Frappe Framework, ERPNext and HRMS.

Proprietary source code, confidential business
information, employee records, applicant documents
and system credentials are not publicly distributed.

All third-party frameworks and software remain
subject to their respective licences.
