# Workspace

## Overview

pnpm workspace monorepo using TypeScript. ESHR Attendance Management System built with React + Vite frontend and Express backend.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5 with express-session
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (ESM bundle)
- **Frontend**: React + Vite + TailwindCSS + shadcn/ui + React Query
- **Auth**: Session-based (express-session with cookie) with SHA-256 password hashing

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── eshr-attendance/    # React + Vite frontend (ESHR Attendance)
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts (seed)
```

## ESHR Attendance System

### Features
- **Roles**: Admin, HR, Employee with data isolation
- **Auth**: Session-based login at /api/auth/login
- **Attendance**: Punch In/Out with late detection (after 10:15 AM), OT tracking (after 7:00 PM)
- **Salary**: Per-day and per-hour calculation with OT amounts
- **Leaves**: Apply/approve/reject (Casual/Sick/Paid/Unpaid) with balance tracking
- **Departments**: CRUD management
- **Holidays**: Calendar with national/regional/company holidays
- **Reports**: Monthly attendance/salary analytics, company dashboard
- **Notifications**: Punch success, late alerts, leave status updates
- **Activity Logs**: Track all changes in the system

### Default Login Credentials
- Admin: `admin@eshr.com` / `admin123`
- HR: `hr@eshr.com` / `hr123`
- Employee: `employee@eshr.com` / `emp123`

### Salary Formula
- Per day salary = Monthly Salary / Working Days in Month
- OT amount = Per Hour Salary × OT Hours
- Final Salary = (Per Day × Present Days) + OT Amount

### Attendance Rules
- Shift: 10:00 AM - 7:00 PM
- Late threshold: after 10:15 AM
- Half-day: working hours < 4h
- OT: after 7:00 PM

## Database Schema

Tables: users, departments, attendance, leaves, leave_balances, salary_records, holidays, notifications, activity_logs

## Routes

### API Server (`/api`)
- `/api/auth` - Authentication (login, logout, me)
- `/api/users` - User management
- `/api/departments` - Department CRUD
- `/api/attendance` - Punch In/Out, history
- `/api/leaves` - Leave management
- `/api/salary` - Salary calculation, payslips
- `/api/holidays` - Holiday calendar
- `/api/notifications` - Notifications
- `/api/reports` - Monthly/company reports, activity logs

### Frontend Routes (`/`)
- `/login` - Login page
- `/` - Dashboard
- `/attendance` - Punch In/Out
- `/history` - Attendance history
- `/leaves` - Leave management
- `/salary` - Salary & payslips
- `/holidays` - Holidays
- `/reports` - Analytics reports
- `/notifications` - Notifications
- `/employees` - Employee management (Admin/HR only)
- `/departments` - Department management (Admin/HR only)
