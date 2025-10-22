# Project Requirements Document (PRD)

## 1. Project Overview

The PBB-P2 Mamberamo Raya Application is a full-stack, web-based platform designed to modernize and streamline the management of the Pajak Bumi dan Bangunan Perdesaan dan Perkotaan (PBB-P2) in Mamberamo Raya Regency. It addresses the current challenges of manual, paper-based tax processes by providing taxpayers (Wajib Pajak) with an intuitive portal for viewing and paying their property taxes, and tax administrators (Administrator Pajak, Pejabat Penilai, Pimpinan Daerah) with robust tools for data management, reporting, and compliance. By consolidating user registration, tax calculation, SPPT generation, payment collection, and GIS-enabled spatial analysis into one system, this platform aims to increase transparency, reduce errors, and accelerate revenue collection.

The key objectives are to deliver a Minimum Viable Product (MVP) that covers core CRUD operations, the tax calculation engine, SPPT generation, and online payment integration. Success will be measured by: 1) seamless onboarding of taxpayers with NIK verification, 2) accurate automated tax assessments (`PBB Terutang = Tarif × (NJOP – NJOPTKP)`), 3) reliable payment processing via Virtual Account and QRIS, and 4) secure, role-based access to both public and administrative dashboards. A secondary objective is to lay the technical groundwork for advanced features—like GIS mapping, executive dashboards, and multi-phase self-service workflows—that can be incrementally added in later releases.

## 2. In-Scope vs. Out-of-Scope

**In-Scope (Version 1 / MVP):**
- User registration and login with NIK verification via Dukcapil API.
- Role-Based Access Control (RBAC) for Wajib Pajak, Administrator Pajak, Pejabat Penilai, Pimpinan Daerah.
- Taxpayer portal (WP Portal): dashboard showing outstanding bills, payment history, SPPT downloads.
- Admin portal: CRUD interfaces for Wajib Pajak and Objek Pajak, tax calculation engine, SPPT generation & download.
- Online payment integration with Midtrans or Xendit (Virtual Account, QRIS).
- Containerized deployment using Docker & docker-compose.
- Basic data models: WajibPajak, ObjekPajak, SPPT, Pembayaran, ZonaNilaiTanah.
- Core unit tests for tax calculation logic.

**Out-of-Scope (Future Phases):**
- Full GIS integration (PostGIS + interactive Leaflet maps).
- Advanced self-service forms (e.g., ownership change, new object registration) and approval workflows.
- Executive KPI dashboards with real-time analytics.
- Migration from Next.js API Routes to a separate NestJS backend.
- Multi-language support and advanced accessibility features.
- Bulk data import/export tools for legacy systems.

## 3. User Flow

A new taxpayer visits the WP Portal, clicks **Sign Up**, and enters their personal data and NIK. The system verifies the NIK against the Dukcapil API in real time. Upon successful verification, the user sets a password and chooses two-factor authentication. They are then redirected to their personal dashboard, where they see a summary of their current tax obligations, any overdue payments, and recent payment history. A clearly labeled sidebar offers links to **View SPPT**, **Make Payment**, and **Account Settings**.

An administrator logs into the Admin Portal using elevated credentials. They land on an overview dashboard showing key metrics: pending service requests, total revenue realized this month, and queue lengths. From the left navigation, they select **Manage Taxpayers** to create, read, update, or delete records. Next, they select **Calculate Taxes** to run the automated mass assessment job. When assessments complete, they can generate SPPT documents in bulk and review payment statuses in **Reconciliation**. Throughout, RBAC ensures each role only sees the functions they’re permitted to use.

## 4. Core Features

- **Authentication & RBAC**: Secure sign-up/sign-in flows; NIK verification; JWT-based sessions; roles for taxpayers and multiple admin levels.
- **Tax Calculation Engine**: Implements formula `PBB Terutang = Tarif × (NJOP – NJOPTKP)` as a reusable service with unit tests.
- **SPPT Generation**: Batch and individual generation of electronic tax bills in PDF format.
- **Payment Integration**: Connect to Midtrans/Xendit for Virtual Account and QRIS payments; webhook handling for real-time status updates.
- **Taxpayer Dashboard**: Summary cards, outstanding amount, payment history table, SPPT download links.
- **Admin Dashboard**: Revenue charts, request queues, reconciliation tables, mass assessment controls.
- **Database Layer**: PostgreSQL with Drizzle ORM; core entities WajibPajak, ObjekPajak (with geometry placeholder), SPPT, Pembayaran.
- **API Endpoints**: Next.js API Routes for authentication, taxpayer operations, admin operations, payment webhooks.
- **Containerization**: Dockerfile and docker-compose for local and production environments.

## 5. Tech Stack & Tools

- **Frontend**: Next.js 15 (App Router), React, TypeScript, shadcn/ui, Tailwind CSS.
- **Backend**: Next.js API Routes (Node.js, TypeScript); plan to migrate to NestJS in the future.
- **Database**: PostgreSQL; Drizzle ORM; PostGIS extension planned.
- **Integrations**: Dukcapil API (NIK verification), Midtrans/Xendit SDKs.
- **Deployment & DevOps**: Docker, docker-compose; environment variables via .env files.
- **IDE & Plugins**: VS Code, optional Cursor AI for pair programming, Windsurf for file navigation.
- **Testing**: Jest for unit tests; supertest for API route tests.

## 6. Non-Functional Requirements

- **Performance**: Page load times under 2 seconds; API response times under 200 ms for standard queries.
- **Security**: OWASP Top 10 compliance; HTTPS enforced; JWT secrets stored securely; environment variables not committed.
- **Scalability**: Horizontal scaling via stateless API containers; database pooling and read replicas.
- **Usability**: Responsive design for desktop and mobile; WCAG AA accessibility baseline.
- **Reliability**: 99.9% uptime SLA; automatic retries on transient errors for external API calls.
- **Maintainability**: Type-safe code; modular folder structure; comprehensive tests and lint rules.

## 7. Constraints & Assumptions

- **Constraints**: Dukcapil API rate limits; payment gateway sandbox vs. production differences; initial lack of PostGIS in MVP.
- **Assumptions**: Docker and PostgreSQL are available in the deployment environment; Dukcapil and payment credentials will be provided; future NestJS license and hosting are planned.

## 8. Known Issues & Potential Pitfalls

- **API Rate Limits**: Dukcapil may throttle excessive NIK verification calls—implement local caching and exponential backoff.
- **Data Migration**: Extending the schema to include PostGIS may require migrations—plan and test database migrations carefully.
- **Payment Webhooks**: Network failures can lead to missed callback events—store webhook payloads and implement retry logic.
- **Role Creep**: RBAC misconfiguration could expose admin features to taxpayers—define explicit permission matrices and enforce via middleware.
- **Future Backend Split**: Migrating from Next.js API routes to NestJS may introduce API contract changes—version your endpoints and use feature toggles.

---

This PRD provides a clear, unambiguous foundation for the AI model to generate detailed technical documents and guides for building the PBB-P2 Mamberamo Raya Application.  