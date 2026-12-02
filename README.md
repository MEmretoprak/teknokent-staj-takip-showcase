<div align="center">

# TeknokentStajTakip

### Full-Stack Enterprise Internship Management & Tracking Platform

🇬🇧 **English** | [🇹🇷 Türkçe](README.tr.md)

[![Status](https://img.shields.io/badge/Source_Code-Private-1f2937?style=for-the-badge&logo=github)](https://github.com/MEmretoprak)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-EF_Core_10-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![SignalR](https://img.shields.io/badge/SignalR-Real--Time-2EA8D3?style=for-the-badge)](https://learn.microsoft.com/aspnet/core/signalr/)

</div>

---

> [!NOTE]
> **Showcase Repository:** The complete source code for **TeknokentStajTakip** is hosted in a private repository. This public repository serves as a technical overview documenting the architecture, features, API design, and technology stack.

---

## Overview

**TeknokentStajTakip** is an end-to-end enterprise internship management and tracking platform built to digitize daily workflows between **Admins**, **Mentors**, and **Interns (Students)**.

The platform pairs an **ASP.NET Core 10** backend (serving both a full-featured **Razor Pages / MVC Web Application** and a **JWT-secured REST API + SignalR Hub**) with a synchronized **Flutter** cross-platform mobile client—enabling real-time task workflows, file deliverable submissions, calendar tracking, evaluations, gamified badges, and instant messaging across web and mobile.

---

## Key Features

### Role-Based Experience

#### Admin Panel
- **Central Dashboard & Analytics:** Global registration statistics, active/passive intern tracking, and program metrics.
- **Application Approvals:** Review, approve, or reject pending student internship applications.
- **Organization Management:** Manage interns, mentors/staff, departments, titles, internship program periods, and announcements.
- **Performance & Gamification:** Manage achievement badges, view leaderboards, and create formal intern evaluations with PDF export support.

#### Mentor Panel
- **Dynamic Mentor Dashboard:** Live overview of assigned interns and pending task submissions awaiting review.
- **Task Assignment (`WorkItem`):** Create and assign scoped tasks with start/due dates, descriptions, categories, and skill tags.
- **Review & Grading Workflow:** Inspect uploaded deliverable files, approve submissions with a **1–100 score**, or request revisions with structured feedback.
- **Task Archive & Live Chat:** Access historical task records and communicate directly with interns in real time.

#### Student (Intern) Panel
- **Personal Dashboard & Profile Analytics:** Track active/completed tasks, skill profile, and progress charts.
- **Deliverable Uploads:** Submit proof-of-work deliverables (e.g., `.pdf`, `.zip`) via multipart file upload directly from web or mobile.
- **Interactive Calendar & Daily Logs:** View schedules, internship workdays, and save daily notes.
- **Gamification & Matchmaking:** Earn achievement badges automatically via `BadgeEvaluationService` and receive skill-based task/match recommendations.
- **Real-Time Messaging:** Instant private messaging with online presence indicators powered by SignalR.

---

## System Architecture

The backend follows a clean, layered architecture separating presentation, REST/WebSocket entry points, business services, and repository-based persistence. Both the Web UI and Flutter mobile client stay synchronized through the shared ASP.NET Core backend.

```mermaid
flowchart TD
    Web["Web Client (Razor Pages / MVC + Bootstrap 5)"]
    Mobile["Mobile Client (Flutter / Dart + Provider)"]

    subgraph Backend["ASP.NET Core 10 Backend"]
        API["REST API Controllers (JWT Bearer Auth)"]
        Hub["SignalR ChatHub (Real-Time Messaging & Presence)"]
        Middleware["Global Exception Middleware & Serilog"]
        Handlers["Handlers & Business Services Layer"]
        Repos["Generic & Domain Repositories (EF Core 10)"]
        Worker["Background Worker (MessageCleanupWorker)"]
    end

    DB[("SQL Server Database")]
    Files[("Deliverable File Storage")]

    Web --> Handlers
    Web <--> Hub
    Mobile -->|HTTPS / JSON| API
    Mobile <-->|WebSockets| Hub
    API --> Middleware --> Handlers
    Hub --> Handlers
    Handlers --> Repos --> DB
    Handlers --> Files
    Worker --> Repos
```

---

## REST API & Real-Time Surface

The mobile client consumes a role-guarded REST API secured with **JWT Bearer Authentication** alongside a persistent **SignalR** connection:

| Endpoint Group | Responsibility | Access Roles |
| :--- | :--- | :--- |
| `/api/auth` | JWT authentication & token issuance | Public |
| `/api/admin` | Dashboard stats, application approvals/rejections, student & mentor management | `Admin` |
| `/api/mentor` | Mentor stats, assigned interns, task assignment, approve (scored) & reject flows | `Mentor` |
| `/api/student` | Intern profile, personal dashboard, assigned mentor lookup | `Student`, Authenticated |
| `/api/workitem` | Work item queries (active/completed), categories, creation & multipart deliverable upload | `Student`, `Mentor`, `Admin` |
| `/api/calendar` | Date-range schedule & calendar event retrieval | `Student` |
| `/api/badges` | Earned achievement badges | `Student` |
| `/api/chat` & `ChatHub` | Chat history, contact discovery, real-time messaging & live online status | Authenticated |

---

## Flutter Mobile Application Modules

The synchronized Flutter client (`stajyertakip_flutter`) implements dedicated screens across all three roles:

- **Authentication:** Login & Student Registration with local JWT persistence (`shared_preferences`).
- **Student Flow:** Student Dashboard, Task List & File Deliverable Picker (`file_picker`).
- **Mentor Flow:** Mentor Dashboard, Assigned Students List, Pending Tasks Review & Task Assignment screen.
- **Admin Flow:** Admin Dashboard, Pending Approvals, Students Directory & Mentors Directory.
- **Real-Time Chat:** Chat List & Live Conversation screen connected via `signalr_netcore`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Framework** | C#, ASP.NET Core 10.0 (Web API, Razor Pages, MVC) |
| **Data & ORM** | SQL Server, Entity Framework Core 10 (Code-First Migrations), Repository Pattern |
| **Auth & Security** | ASP.NET Core Identity, JWT Bearer Authentication, Role-Based Access Control |
| **Real-Time & Background** | ASP.NET Core SignalR (`ChatHub`), Hosted Background Services |
| **Utilities & Observability** | AutoMapper 16.2, Serilog (Structured File Logging), Global Exception Middleware |
| **Web Frontend** | Bootstrap 5.3, Modular CSS/JS, FullCalendar.js, SweetAlert2, html2pdf.js |
| **Mobile Client** | Flutter, Dart 3.13, Provider, `http`, `signalr_netcore`, `shared_preferences`, `file_picker` |

---

## Contact & Demo

Interested in a technical walkthrough or live demo? Feel free to reach out via [GitHub (@MEmretoprak)](https://github.com/MEmretoprak).
