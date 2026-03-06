# SwipeTask — Application Documentation

**For academic review and project understanding**

*Version 2.0.0 · Last updated: March 2025*

---

## Table of Contents

1. [Overview](#1-overview)
2. [Purpose and Audience](#2-purpose-and-audience)
3. [Architecture and Technology](#3-architecture-and-technology)
4. [User Roles and Flows](#4-user-roles-and-flows)
5. [Features in Detail](#5-features-in-detail)
6. [Data Model](#6-data-model)
7. [Real-Time and Background Behavior](#7-real-time-and-background-behavior)
8. [Security and Authentication](#8-security-and-authentication)
9. [Setup and Running the Application](#9-setup-and-running-the-application)
10. [Features Coming Soon](#10-features-coming-soon)

---

## 1. Overview

**SwipeTask** (also branded as **AccountrixTeam** in the student UI) is a web-based **student–teacher collaboration platform** for managing classes, teams, tasks, and progress. Teachers create classes and teams, assign tasks, view submissions, and monitor team health. Students see their teams and tasks, submit work (with optional file attachments), use a swipe-based task view, and collaborate via chat, shared notes, and file sharing.

A distinguishing feature is **AI-based progress tracking**: the system computes metrics (timeliness, velocity, engagement, work balance, rework, scope remaining), assigns risk levels (green / yellow / red) to teams, and surfaces insights so teachers can intervene early.

The application is **single-host**: one Node.js server serves the frontend (HTML/CSS/JS) and the REST API, with **Socket.IO** for real-time chat and progress updates.

---

## 2. Purpose and Audience

- **Purpose:** Support structured collaboration in educational settings—task assignment, submission, team communication, and data-driven progress monitoring—with a mobile-friendly, themeable student experience.
- **Primary users:**  
  - **Teachers** — class/team/task management, viewing submissions, AI progress dashboard, chat and files.  
  - **Students** — viewing and completing tasks, submitting work, chatting with the team, shared notes and files, swipe-based task management, theme customization.

The app is suitable for course projects, group assignments, and any setting where instructors need to track multiple teams and want automated visibility into which teams are on track or at risk.

---

## 3. Architecture and Technology

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Browser (Client)                           │
│  login · signup · teacher-dashboard · student-dashboard           │
│  (HTML, CSS, Vanilla JS, Socket.IO client)                        │
└────────────────────────────┬────────────────────────────────────┘
                              │ HTTP / WebSocket
┌─────────────────────────────▼────────────────────────────────────┐
│                   Node.js Server (Express)                        │
│  • Static files (frontend/)                                       │
│  • REST API: /api/auth, /api/teacher, /api/student,               │
│              /api/shared, /api/progress                            │
│  • Socket.IO (chat, progress_updated)                             │
│  • Cron (progress calculations)                                   │
└─────────────────────────────┬────────────────────────────────────┘
                              │
┌─────────────────────────────▼────────────────────────────────────┐
│                     MySQL Database                                │
│  users, classes, teams, tasks, submissions, messages,             │
│  notes, files, team_metrics, task_events, team_insights            │
└─────────────────────────────────────────────────────────────────┘
```

- **Single process:** One server process serves both the web UI and the API; no separate frontend build step.
- **Real-time:** Socket.IO is attached to the same HTTP server; clients join team rooms for chat and listen for `progress_updated` for the AI progress tracker.

### 3.2 Tech Stack

| Layer        | Technology |
|-------------|------------|
| Backend     | Node.js, Express.js |
| Database    | MySQL 8 |
| Auth        | JWT (JSON Web Tokens), bcrypt for password hashing |
| Real-time   | Socket.IO (WebSocket + polling) |
| File upload | Multer (in-memory then stored in DB as LONGBLOB) |
| Scheduling  | node-cron (daily/hourly progress jobs) |
| Frontend    | Vanilla HTML5, CSS3, JavaScript (no framework) |
| Icons       | Font Awesome |

### 3.3 Project Structure (Simplified)

```
SwipeTask/
├── backend/
│   ├── server.js              # Entry point, Express, Socket.IO, cron
│   ├── config/database.js     # MySQL connection pool
│   ├── middleware/auth.js     # JWT + role checks
│   ├── routes/
│   │   ├── auth.js            # Signup, login
│   │   ├── teacher.js         # Classes, teams, tasks, submissions
│   │   ├── student.js         # Teams, tasks, submit, status, reassign
│   │   ├── shared.js          # Chat, notes, team files
│   │   └── progress.js        # Progress API (teacher/student/admin)
│   ├── services/
│   │   ├── progressService.js # Metrics, risk, insights
│   │   └── cronService.js     # Scheduled progress runs
│   └── database/
│       ├── schema.sql         # Core tables
│       └── progress_schema.sql# team_metrics, task_events, team_insights
├── frontend/
│   ├── login.html, signup.html, intro.html
│   ├── teacher-dashboard.html / .js
│   ├── student-dashboard.html / .js
│   ├── progress-tracker.js / .css   # AI progress UI component
│   └── styles.css
├── package.json, .env (optional)
└── DOCUMENTATION.md (this file)
```

---

## 4. User Roles and Flows

### 4.1 Teacher

- **Sign up / Log in** → Choose role “Teacher.”
- **Dashboard:** List of classes (with optional expiry dates). Each class shows team count.
- **Inside a class:** Create teams; for each team, add students by email, create tasks, assign tasks to a student or “whole team.”
- **Tasks:** Have title, description, due date; can be pending, in progress, completed, or postponed. Teachers see all submissions and can download submission files.
- **AI Progress:** Per-class view of all teams with risk bands (green/yellow/red), sparklines, and detailed metrics/insights.
- **Communication:** Team chat and shared team files (upload/download).

### 4.2 Student

- **Sign up / Log in** → Choose role “Student.”
- **Dashboard:** Teams the student belongs to; progress timeline; upcoming deadlines; quick access to tasks, chat, notes, files.
- **Tasks:** Grouped into “My Tasks,” “Team Tasks,” and “Others’ Tasks.” Students can submit (text + files), update status, and reassign tasks to teammates (when allowed).
- **Swipe view:** Card-based interface; swipe right = complete, left = postpone, up = in progress, down = delete (for own tasks only). Provides a quick, mobile-friendly way to triage tasks.
- **Collaboration:** Real-time team chat, collaborative notes (with attachments), and team file area (download; upload if implemented).
- **Theme:** Multiple color themes with preference persisted in the browser.

---

## 5. Features in Detail

### 5.1 Class and Team Management (Teacher)

- **Classes:** Name, description, optional expiry date. One teacher per class.
- **Teams:** Created inside a class; each team has a name. Students are added by email (must already have an account).
- **Team membership:** Stored in `team_members`; a user can be in multiple teams (in different classes).

### 5.2 Task Lifecycle

- **Creation:** Teacher (or student, for their team) creates a task with title, description, due date; assigns to a specific user or “team.”
- **States:** `pending` → `in_progress` → `completed` or `postponed`. Status updates are used by the progress service for timeliness and velocity.
- **Submission:** Students submit text and/or files; multiple submissions per task are allowed (tracked for “rework” in progress metrics).
- **Reassignment:** Students can reassign tasks to other team members (configurable by flow).

### 5.3 Swipe Interface (Student)

- **Swipe right:** Mark task complete.
- **Swipe left:** Postpone.
- **Swipe up:** Mark in progress.
- **Swipe down:** Delete (only for tasks the student created for themselves).
- Implemented with touch and mouse-friendly gestures; works on mobile and desktop.

### 5.4 Chat, Notes, and Files (Shared)

- **Chat:** Per-team message list; new messages sent via REST and broadcast via Socket.IO to users in the same team room. Messages stored in `messages`.
- **Notes:** Per-team notes with title and content; attachments supported; created/edited by team members (and teacher). Stored in `notes` and `note_attachments`.
- **Files:** Team-level file sharing (upload/list/download); files stored as BLOBs in `files`.

### 5.5 AI Progress Tracking

- **Goal:** Give teachers an at-a-glance view of which teams are on track (green), need attention (yellow), or are at risk (red), with reasons and trends.
- **Metrics (per team, per week):**
  - **Timeliness:** Percentage of tasks completed on time.
  - **Velocity:** Tasks completed per week.
  - **Engagement:** Combined score from chat activity and submissions.
  - **Work balance:** Gini-style measure of how evenly work is distributed.
  - **Rework:** Share of tasks with multiple submissions.
  - **Scope remaining:** Share of tasks still incomplete.
- **Scores:** A **progress score** (0–100, higher = better) and a **risk score** (0–100, higher = more risk) are computed from these metrics. **Risk band** is derived from the risk score (e.g., green &lt; 40, yellow 40–69, red ≥ 70).
- **Insights:** The progress service generates textual insights and recommendations (e.g., “Low engagement,” “Work imbalance”) stored in `team_insights`.
- **Automation:** Cron runs progress calculation daily (e.g., 2 AM) and hourly during the day; on task/submission changes, progress can be triggered and Socket.IO emits `progress_updated` so teacher dashboards refresh.
- **UI:** Teacher sees a grid of team cards (color by risk), sparklines for recent weeks, and a detail view with full metrics and insights.

---

## 6. Data Model

### 6.1 Core Tables

| Table             | Purpose |
|------------------|--------|
| `users`          | Teachers and students (name, email, password_hash, role). |
| `classes`        | Class name, description, teacher_id, optional expiry_date. |
| `teams`          | Team name, class_id, created_by. |
| `team_members`   | team_id, user_id (unique per team). |
| `tasks`          | title, description, due_date, status, assigned_to (nullable), team_id, created_by. |
| `task_submissions` | task_id, submitted_by, submission_text, submitted_at. |
| `submission_files` | submission_id, file data (LONGBLOB). |
| `messages`       | team_id, user_id, message, created_at. |
| `notes`          | team_id, title, content, created_by, last_edited_by. |
| `note_attachments` | note_id, file data. |
| `files`          | team_id, uploaded_by, filename, file_data (LONGBLOB). |

### 6.2 Progress-Tracking Tables

| Table          | Purpose |
|----------------|--------|
| `team_metrics` | Weekly snapshot: team_id, week range, the six metrics, progress_score, risk_score, risk_band, risk_reasons (JSON), task counts. |
| `task_events`  | Event log for tasks (created, status change, submitted, etc.) for analytics. |
| `team_insights`| AI-generated insight text, type, severity, team_id, active/resolved. |

Relations and indexes are defined in `backend/database/schema.sql` and `backend/database/progress_schema.sql`.

---

## 7. Real-Time and Background Behavior

- **Socket.IO:** On connection, clients join rooms by team ID (`join_team`). Chat messages are emitted to the same room so all members (and teacher) see them immediately. Progress updates are broadcast via `progress_updated` so open teacher dashboards can refresh the progress view.
- **Cron:** `cronService` runs the progress pipeline for all teams on a schedule (e.g., daily and hourly). It uses `progressService` to compute metrics, persist to `team_metrics` and `team_insights`, and can trigger Socket.IO notifications.

---

## 8. Security and Authentication

- **Registration:** Signup with name, email, password, role (teacher/student). Passwords are hashed with bcrypt.
- **Login:** Returns a JWT. The frontend stores the token and sends it in the `Authorization: Bearer <token>` header for API requests.
- **Authorization:** Middleware verifies JWT and optionally enforces role (`requireRole('teacher')` or `'student')`). Routes ensure teachers only access their classes/teams and students only their teams.
- **Data:** Parameterized SQL is used throughout to avoid injection. File uploads are validated and size-limited.

---

## 9. Setup and Running the Application

- **Prerequisites:** Node.js (v14+), MySQL 8, npm.
- **Install:** `npm install` in the project root.
- **Configuration:** Set database and JWT in environment variables (or `.env`). Common variables: `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `JWT_SECRET`, `PORT`.
- **Database:** Create the database and run `backend/database/schema.sql` and `backend/database/progress_schema.sql` (or use the project’s migration/setup scripts if provided).
- **Run:** `npm start` (or the script defined in `package.json`). Server listens on the configured port (e.g., 3000 or 8080). Open the base URL in a browser to get login/signup; after login, teachers and students are redirected to their respective dashboards.

For detailed steps, see the project’s **README.md** and **INSTALLATION.md**.

---

## 10. Features Coming Soon

The following features are planned or under consideration for future versions. They are not yet implemented but indicate the intended direction of the product.

### 10.1 Time Scheduling

- **Calendar view** for tasks and deadlines (per team or per class).
- **Scheduling of meetings** or office hours linked to teams/classes.
- **Reminders and notifications** (e.g., email or in-app) for upcoming due dates or scheduled events.
- **Recurring tasks** (e.g., weekly check-ins or biweekly deliverables).

### 10.2 Canvas LMS Integration

- **Integration with Canvas** (or similar LMS) for:
  - **Score sync:** Push grades or completion status from SwipeTask into the Canvas gradebook so that task completion or rubric scores appear in the course.
  - **Class and roster sync:** Import course sections and enrollments so that classes and team membership in SwipeTask stay aligned with Canvas.
  - **Assignment linking:** Optionally link SwipeTask tasks to Canvas assignments for a single source of truth and consistent deadlines.

### 10.3 When2Meet-Style Meeting Finder

- **Availability collection:** Team members (and optionally the teacher) mark when they are available (e.g., by time slots or calendar blocks).
- **Best-time suggestion:** The system suggests one or more meeting times that maximize attendance or minimize conflict.
- **Integration with team context:** Tie suggested times to a specific team or class so that scheduling is in-context (e.g., “Schedule team meeting” from the team page).

### 10.4 Enhanced Team Tools

- **Roles within a team:** e.g., lead, scribe, reviewer (stored and displayed; optional use in task assignment or permissions).
- **Team agreements or contracts:** Simple templates (e.g., expectations, meeting cadence) that teams can fill and teachers can view.
- **Peer feedback or peer review:** Optional workflow where teammates can give short feedback or ratings on submissions before or after teacher grading.
- **Subteam or “buddy” grouping:** For large teams, optional sub-groups for certain tasks or check-ins.

### 10.5 Notifications and Communication

- **Email digests:** Daily or weekly summaries (e.g., new tasks, overdue items, team risk level) for teachers and optionally students.
- **In-app notification center:** Bell or inbox for task assignments, submission receipts, and progress alerts.
- **Optional Slack/Teams/Microsoft 365 integration:** Notify or mirror important events (e.g., new task, team at risk) to an external channel.

### 10.6 Reporting and Export

- **Export progress data:** CSV or Excel export of team metrics and risk over time for use in reports or research.
- **PDF reports:** One-click report per team or per class (summary + charts) for sharing with co-instructors or administrators.
- **Custom date ranges:** Filter progress and reports by semester, quarter, or custom interval.

### 10.7 Accessibility and Localization

- **Improved accessibility:** ARIA labels, keyboard navigation, and screen-reader-friendly structure across dashboards and swipe interface.
- **Localization (i18n):** Support for multiple languages (e.g., Spanish, French) for labels and messages so the app can be used in diverse institutional settings.

### 10.8 Mobile and Offline

- **Progressive Web App (PWA):** Installable app, optional offline caching for viewing tasks and notes, with sync when back online.
- **Push notifications:** Browser (or future native) push for deadlines and team updates.

---

This document summarizes what the application does, how it is built, and what is planned next. For implementation details, API endpoints, and troubleshooting, see **README.md**, **FILE_DESCRIPTIONS.md**, and **AI_PROGRESS_FEATURE_SUMMARY.md** in the repository.
