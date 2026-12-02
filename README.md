# Local ICT Support Management System

A web-based system for managing ICT support requests, equipment, and maintenance in one workspace. Staff can report and follow issues, while support teams can assign work, track service levels, manage assets, and coordinate maintenance.

This project was independently designed and developed by Kaleb Teshome. It was submitted as a group project.

## Features

- **Support tickets:** Create and categorize requests, set priority, assign technicians, add comments and attachments, and follow status and history.
- **Service-level tracking:** Track due dates and SLA status, pause tickets when blocked, and escalate tickets that need attention.
- **Asset inventory:** Catalog equipment and consumables, record assignments, manage requests and returns, and track stock levels and asset history.
- **Maintenance:** Schedule and track maintenance work, record parts used, and request approvals for selected actions.
- **User roles:** Separate access for staff, technicians, managers, and administrators.
- **Dashboards and reports:** Review support, asset, and maintenance activity.
- **Notifications and knowledge base:** Keep users informed about ticket activity and make support guidance available.
- **Live updates:** Use Socket.IO for real-time notifications.

## Technology

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Node.js, Express, TypeScript
- **Data:** PostgreSQL with Prisma ORM
- **Authentication:** JWT-based sessions, HTTP-only cookies, and bcrypt password hashing
- **Live updates:** Socket.IO

## Project structure

```text
.
├── backend/       # Express API, Prisma schema, and database utilities
├── frontend/      # Next.js web application
├── package.json   # Root development scripts
└── README.md
```

## Run locally

### Prerequisites

- Node.js and npm
- A PostgreSQL database

### Install dependencies

Run these commands from the repository root:

```bash
npm install
npm --prefix backend install
npm --prefix frontend install
```

### Configure the backend

Create `backend/.env` with your PostgreSQL connection string and a private JWT signing secret:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE?schema=public"
JWT_SECRET="replace-with-a-long-random-secret"
```

Keep real credentials out of source control.

### Set up the database and start the apps

From the repository root:

```bash
npm run db:generate
npm run db:push
npm run dev
```

The development script starts the backend and frontend together. The backend runs on port `3000`; the frontend runs on port `3001`.

## Other commands

```bash
npm run build:frontend
npm --prefix backend run lint
npm --prefix frontend run lint
```

## Project context

This system was built as an ICT Support Management System for an academic project. The implementation covers ticket workflows, asset management, maintenance tracking, access roles, and related support operations.
