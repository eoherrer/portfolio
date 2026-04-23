# 👨‍💻 Eder Herrera — Backend & Full Stack Portfolio

Senior Backend / Full Stack Engineer with 10+ years of experience building enterprise integrations, government platforms, and cloud-connected APIs. This repo serves as a portfolio overview — not the source code itself, but a breakdown of what I've built, the problems I solved, and the decisions behind the architecture.

---

## 📁 Projects

- [GIO Platform — Multi-institutional Case Management System](#gio-platform)

---

## GIO Platform

> **Multi-institutional case management system for the Guatemalan government, funded by the U.S. INL (Bureau of International Narcotics and Law Enforcement)**

**Repos:** `gio-core` (NestJS API) · `gio-web` (Angular frontend)  
**Status:** Deployed and in active use across 7 government institutions  
**Role:** Lead Backend Engineer — designed and built the entire backend architecture

---

### The Problem

Seven Guatemalan government agencies needed to coordinate on joint operations — sharing case files, tracking deadlines, managing meetings, and generating official reports. Each institution had its own users, their own permission rules, and strict requirements around data isolation. Everything had to run on a single platform, but no institution could see another's internal data unless explicitly shared.

On top of that, the system needed to handle real-time notifications, file attachments, dynamic forms, and exportable PDF/Excel reports — all while supporting role-based access at a very granular level.

---

### What I Built

#### Backend — `gio-core` (NestJS 11 + PostgreSQL + TypeORM)

The API powers the entire platform. Here's what was technically interesting:

**Multi-tenant RBAC**
Each user belongs to an institution and has a role (`super_admin`, `admin_institucional`, `coordinador`, `analista`, `viewer`). Permissions are stored as JSONB in PostgreSQL, which allowed flexible per-role configuration without schema changes. Institution-level isolation is enforced at the query layer — every data access goes through an institution-scoped context.

**Case Management Engine**
The `Case` entity is the core of the system. Cases can be assigned to users or groups, linked to multiple institutions simultaneously, have deadlines with automatic alert triggers at 50%, 75%, and 95% of elapsed time, and support dynamic data fields defined by configurable templates. State transitions are tracked with a full history log.

**Async Notification System**
Real-time notifications are delivered over WebSocket (Socket.IO). Background jobs — like deadline alerts and assignment notifications — are processed asynchronously using Bull queues backed by Redis. Email delivery goes through Nodemailer with a configurable SMTP setup (MailHog in dev).

**Audit Trail**
Every significant action writes to an immutable `AuditLog` table. This was a hard requirement given the law enforcement context.

**Document Management**
Files (PDF, Word, Excel, images) are uploaded with multipart/form-data, stored with checksum validation, and scoped to the institution that uploaded them.

**PDF & Excel Generation**
Meeting minutes and analytics reports are exported server-side using PDFKit and ExcelJS — no client-side generation.

**Stack:**
```
NestJS 11 · TypeScript 5 · PostgreSQL · TypeORM · Passport.js / JWT
Socket.IO · Bull + Redis · PDFKit · ExcelJS · Nodemailer · Swagger
```

---

#### Frontend — `gio-web` (Angular 20 + Angular Material)

Built as a standalone Angular app with lazy-loaded feature modules. Main pieces:

- **JWT auth** with automatic silent refresh 1 minute before token expiry
- **HTTP interceptor** that injects the Bearer token on every request
- **Real-time notifications** via Socket.IO client with unread badge counter
- **Dynamic forms** driven by template configuration from the backend
- **Deadline indicators** that visually warn at 50%, 75%, and 95% thresholds
- **Analytics dashboard** with Chart.js — breakdowns by status, priority, institution, and user
- **Meeting minutes** with PDF generation and RSVP tracking
- **Role-based UI** — modules and actions are conditionally rendered based on the user's role

**Stack:**
```
Angular 20 · TypeScript 5 · Angular Material · Chart.js
Socket.IO Client · JWT · SCSS · Karma / Jasmine
```

---

### Architecture Overview

```
                        ┌─────────────────────────────┐
                        │        Angular Frontend       │
                        │  (Lazy modules · JWT · WS)    │
                        └────────────┬────────────────-─┘
                                     │ REST + WebSocket
                        ┌────────────▼─────────────────┐
                        │         NestJS API            │
                        │  Auth · Cases · Meetings      │
                        │  Analytics · Notifications    │
                        └──────┬──────────┬────────────┘
                               │          │
              ┌────────────────▼┐   ┌─────▼──────────┐
              │   PostgreSQL    │   │  Redis (Bull)   │
              │  (TypeORM +     │   │  Async queues   │
              │   JSONB RBAC)   │   │  for notifs     │
              └─────────────────┘   └────────────────-┘
```

**Key patterns:**
- Institution-scoped data access enforced at the service layer
- RBAC via JSONB permissions — flexible without requiring migrations for permission changes
- Background jobs decoupled from the request cycle via Bull/Redis
- Immutable audit log — no updates, no deletes, append-only

---

### Modules & API Surface

| Module | Endpoints | Notes |
|---|---|---|
| `auth` | login, refresh, logout, profile | Passport.js + JWT rotation |
| `cases` | full CRUD + state, assignment, notes, institutions | Core entity |
| `templates` | CRUD + field management + reorder | Dynamic form builder |
| `meetings` | CRUD + RSVP + attendance + minutes + PDF | Full meeting lifecycle |
| `notifications` | list, unread count, mark read | WS + queue-backed |
| `analytics` | summary, by-state/priority/institution/user, export | Excel + PDF |
| `users` | CRUD + role assignment | |
| `institutions` | CRUD + activation | Multi-tenant anchor |
| `groups` | CRUD + membership | Assignment targets |

Full OpenAPI docs available at `/api/docs` when running locally.

---

### Database Entities (18 tables)

`User` · `Institution` · `Role` · `Group` · `Case` · `CaseState` · `CaseNote` · `CaseDocument` · `CaseHistory` · `CaseData` · `CaseInstitution` · `Template` · `TemplateField` · `Notification` · `AuditLog` · `Meeting` · `MeetingParticipant` · `MeetingMinute`

---

### What I'm Most Proud Of

The RBAC + multi-tenant layer. Getting the data isolation right — where the same NestJS codebase serves 7 institutions, each with their own users and roles, without any cross-contamination — required careful design at the entity, service, and query levels. And doing it with JSONB permissions meant the product team could change what a `coordinador` can do without touching the database schema.

The async notification system was also a good challenge — getting Socket.IO and Bull to work together cleanly, so real-time delivery happens when the user is connected and email fallback kicks in when they're not.

---

## 📬 Contact

- **GitHub:** [github.com/eoherrer](https://github.com/eoherrer)
- **LinkedIn:** https://www.linkedin.com/in/eder-herrera-b25a664a/
- **Email:** eoherrer@gmail.com
