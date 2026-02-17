# 🔨 WorkBridge — Labour & Gig Marketplace Platform

> A full-stack, dual-sided job marketplace connecting clients who need skilled workers with workers ready to take jobs or offer gigs — complete with an admin layer for platform oversight and payment verification.

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Passport](https://img.shields.io/badge/Laravel_Passport-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHPUnit](https://img.shields.io/badge/PHPUnit-366488?style=for-the-badge&logo=php&logoColor=white)

---

## 📌 Overview

WorkBridge is a full-stack labour marketplace platform that operates as a two-sided network: **clients** post jobs or browse available workers, and **workers** accept job requests or list their own gig offerings. The platform is built on Laravel with a React Native mobile application, ensuring workers and clients can engage with the marketplace from any device.

The system supports two distinct job-flow models — **job posting** (client-initiated) and **gig listing** (worker-initiated) — creating a flexible marketplace that mirrors real-world labour dynamics. An administrator layer handles platform governance, user verification, and payment confirmation.

---

## 🧩 Core Features

### 👷 Worker Features
- Register and build a worker profile with skills, experience, and availability
- Browse and apply for jobs posted by clients
- Create and publish personal **Gig listings** — predefined services clients can directly hire
- Track job application status and active assignments
- Manage earnings and view payment history

### 🏢 Client Features
- Post jobs with detailed requirements, location, duration, and budget
- Browse worker profiles and gig listings to find the right match
- Directly hire workers via their gig offerings
- Manage active jobs, review applicants, and confirm completions
- Submit payments for completed work

### 🛡️ Admin Features
- Full platform oversight — manage users (clients and workers), job listings, and gig posts
- Payment verification and dispute resolution center
- Content moderation — approve, suspend, or remove listings and profiles
- Platform analytics and reporting dashboard

### 💳 Payment & Verification Flow
- Structured payment workflow: client submits payment → admin verifies → worker receives confirmation
- Payment status tracking at every stage
- Manual verification layer for fraud prevention and trust-building

---

## 🔐 Role-Based Access Control

| Role | Description |
|------|-------------|
| **Admin** | Full platform control — users, payments, content moderation |
| **Client** | Post jobs, browse workers/gigs, hire and pay |
| **Worker/Contractor** | Apply to jobs, list gigs, manage assignments |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend Framework** | Laravel (PHP) |
| **API Authentication** | Laravel Passport (OAuth2) |
| **Mobile App** | React Native |
| **Frontend (Web)** | jQuery, Bootstrap 5, Blade Templates |
| **Database** | MySQL |
| **Testing** | PHPUnit (Backend unit & feature tests) |
| **API Architecture** | RESTful API (consumed by mobile app) |

---

## 🏗️ Architecture

WorkBridge follows a **decoupled architecture** — the Laravel backend serves as both a traditional web application and a RESTful API gateway for the React Native mobile application. Laravel Passport manages OAuth2 token-based authentication for all mobile API consumers.

**Key architectural decisions:**
- **Dual job-flow model** — Separate workflows for job postings (client → worker) and gig listings (worker → client), each with independent state machines
- **OAuth2 API layer** — Passport-secured endpoints expose all marketplace functions to the mobile app
- **Role-based middleware** — Route-level guards enforce access control across all three user roles
- **Payment state machine** — Explicit status transitions (pending → submitted → verified → complete) prevent unauthorized state changes

---

## 📸 System Modules

```
WorkBridge
├── Authentication (Web + OAuth2 Mobile)
├── User Management
│   ├── Worker Profiles & Skill Sets
│   └── Client Profiles & Company Details
├── Job Marketplace
│   ├── Job Post Creation & Management (Client)
│   ├── Job Application & Acceptance (Worker)
│   └── Job Status Lifecycle
├── Gig Marketplace
│   ├── Gig Listing Creation (Worker)
│   ├── Gig Discovery & Hiring (Client)
│   └── Gig Order Management
├── Payment Module
│   ├── Payment Submission (Client)
│   ├── Verification Workflow (Admin)
│   └── Earnings Dashboard (Worker)
├── Admin Panel
│   ├── User & Content Management
│   ├── Dispute Resolution
│   └── Platform Analytics
└── React Native Mobile App
    ├── Worker Mobile Experience
    └── Client Mobile Experience
```

---

## 🧪 Testing

Backend test coverage is implemented using **PHPUnit**, covering:
- Unit tests for core business logic (job matching, payment state transitions)
- Feature tests for API endpoints (authentication, job CRUD, gig CRUD)
- Role-permission boundary tests

---

## 🚀 Key Achievements

- Engineered a **dual-sided marketplace** supporting both client-initiated job posts and worker-initiated gig listings, creating a flexible labour ecosystem that serves both demand and supply sides simultaneously
- Implemented a **Laravel Passport OAuth2 API gateway** providing secure, token-authenticated access for the React Native mobile application
- Designed a **structured payment verification workflow** with an explicit admin-mediated state machine, reducing fraud risk and building trust across both sides of the marketplace
- Developed a **comprehensive admin panel** enabling full platform governance — user management, content moderation, payment verification, and analytics — from a single interface
- Built and maintained a **PHPUnit test suite** covering critical API endpoints, business logic, and role-permission boundaries to ensure platform reliability

---

> Connecting workers with opportunity — one job at a time.
