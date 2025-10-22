# Backend Structure Document

## 1. Backend Architecture

This section describes how the backend is organized, the frameworks and patterns it uses, and how it ensures the system can grow, stay clean, and run fast.

- **Framework & Pattern**
  - Next.js 15 with API Routes handles HTTP requests, business logic, and database access in a single project.
  - Drizzle ORM provides a type-safe way to interact with PostgreSQL, reducing runtime errors.
  - We follow a **modular service pattern**: business logic (tax calculations, external API calls) is isolated from routing and data access.
- **Scalability**
  - Stateless API Routes make it easy to spin up multiple instances behind a load balancer.
  - The code can migrate to a dedicated NestJS service later for even finer-grained modules.
- **Maintainability**
  - Clear folder structure separates concerns (authentication, integrations, tax engine).
  - TypeScript everywhere ensures consistent types from database models to API responses.
- **Performance**
  - Server-Side Rendering (SSR) for public pages caches rendered pages for faster load times.
  - Drizzle ORM compiles optimized SQL queries under the hood.

## 2. Database Management

This section explains which database systems we use, how data is organized, and important practices to keep data safe and consistent.

- **Database Technology**
  - PostgreSQL (relational SQL database)
  - PostGIS extension for geospatial data (land parcels, building footprints)
- **Data Organization**
  - Core entities: WajibPajak (taxpayer), ObjekPajak (tax object), SPPT (tax bill), Pembayaran (payment record), ZonaNilaiTanah (land value zone)
  - Reference tables for master data: tax rates, geographic zones, user roles
  - Geometry fields use PostGIS types (`geometry(Point, 4326)`, `geometry(Polygon, 4326)`)
- **Data Access**
  - Drizzle ORM defines tables and relationships in a central schema file.
  - Migration scripts manage schema changes over time.
- **Best Practices**
  - Use transactions for multi-step operations (e.g., creating a bill and recording payment).
  - Indexes on common query fields (user ID, geographic zone, SPPT status).
  - Connection pooling via environment settings to optimize database connections.

## 3. Database Schema

Below is a human-readable summary of the main tables. A sample SQL schema follows for key entities.

### Human-Readable Tables

- **Users (WajibPajak & Admin Users)**
  - id (primary key)
  - username, email, password_hash
  - role (taxpayer, admin, evaluator, regional head)
  - related audit fields (created_at, updated_at)

- **Objek Pajak (Tax Object)**
  - id, owner_id (ref to Users)
  - address, land_area, building_area
  - location (PostGIS geometry)
  - zone_id (ref to ZonaNilaiTanah)

- **Zona Nilai Tanah (Land Value Zone)**
  - id, name, value_per_m2
  - geometry area for the zone

- **SPPT (Tax Bill)**
  - id, objek_id (ref to Objek Pajak)
  - year, njop, njoptkp, tax_rate
  - amount_due, due_date, status

- **Pembayaran (Payments)**
  - id, sppt_id (ref to SPPT)
  - paid_amount, paid_at, payment_method
  - transaction_reference

### SQL Schema Sample (PostgreSQL)

```sql
-- Users table
type enum_user_role AS ENUM ('taxpayer', 'admin', 'evaluator', 'regional_head');
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username TEXT NOT NULL UNIQUE,
  email TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  role enum_user_role NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Land Value Zones
CREATE TABLE zona_nilai_tanah (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  value_per_m2 NUMERIC NOT NULL,
  area geometry(Polygon, 4326)
);

-- Tax Objects
CREATE TABLE objek_pajak (
  id SERIAL PRIMARY KEY,
  owner_id INTEGER REFERENCES users(id),
  address TEXT NOT NULL,
  land_area NUMERIC NOT NULL,
  building_area NUMERIC,
  location geometry(Point, 4326),
  zone_id INTEGER REFERENCES zona_nilai_tanah(id)
);

-- Tax Bills (SPPT)
CREATE TABLE sppt (
  id SERIAL PRIMARY KEY,
  objek_id INTEGER REFERENCES objek_pajak(id),
  year INTEGER NOT NULL,
  njop NUMERIC NOT NULL,
  njoptkp NUMERIC NOT NULL,
  tax_rate NUMERIC NOT NULL,
  amount_due NUMERIC NOT NULL,
  due_date DATE NOT NULL,
  status TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Payments
CREATE TABLE pembayaran (
  id SERIAL PRIMARY KEY,
  sppt_id INTEGER REFERENCES sppt(id),
  paid_amount NUMERIC NOT NULL,
  paid_at TIMESTAMPTZ DEFAULT NOW(),
  payment_method TEXT NOT NULL,
  transaction_ref TEXT
);
```  

## 4. API Design and Endpoints

This section outlines how the frontend and backend talk to each other and which API paths are available.

- **Approach**: RESTful API Routes in Next.js
- **Authentication**
  - POST `/api/auth/signup` – create a new user (taxpayer or admin)
  - POST `/api/auth/login` – sign in and receive a JWT
- **User Management**
  - GET `/api/users/me` – current user profile
  - GET `/api/users/:id` – admin-only: fetch any user
- **Tax Object (ObjekPajak)**
  - GET `/api/objects` – list objects owned by the user
  - POST `/api/objects` – create a new tax object
  - PUT `/api/objects/:id` – update object details
- **SPPT (Tax Bills)**
  - GET `/api/sppt` – list bills for current user
  - POST `/api/sppt/generate` – admin-only: generate bills for a year
  - GET `/api/sppt/:id` – fetch bill details
- **Payments**
  - POST `/api/payments` – record a payment (webhook support)
  - GET `/api/payments` – list payments for current user
- **Integrations**
  - GET `/api/integrations/dukcapil/verify?nik=...` – verify NIK
  - POST `/api/integrations/payment-gateway/webhook` – receive payment notifications

## 5. Hosting Solutions

Here we cover where the backend runs and why we chose these environments.

- **Cloud Provider**: DigitalOcean, AWS, or local government cloud
- **Containerization**: Docker + Docker Compose for consistent dev, staging, production
- **Benefits**
  - **Reliability**: Managed database and VM failover options
  - **Scalability**: Easy to add more API server instances behind a load balancer
  - **Cost-effectiveness**: Pay-as-you-go instances and database plans

## 6. Infrastructure Components

This section explains the supporting pieces that make the backend fast and responsive.

- **Load Balancer** (e.g., AWS ELB or DigitalOcean Load Balancer)
  - Distributes incoming traffic across multiple API server instances
- **Caching**
  - In-memory cache (Redis) for repeated queries: user sessions, tax rates
- **Content Delivery Network (CDN)**
  - Serve static assets and SSR page fragments closer to users (e.g., Cloudflare)
- **Message Queue** (optional for future)
  - RabbitMQ or AWS SQS for offloading heavy tasks (mass bill generation)
- **Reverse Proxy**
  - NGINX or Traefik to handle SSL termination and route requests to containers

## 7. Security Measures

We follow industry best practices to protect data and comply with regulations.

- **Authentication & Authorization**
  - JWT-based authentication
  - Role-Based Access Control (RBAC) to restrict endpoints by user role
- **Data Encryption**
  - HTTPS/TLS for all network traffic
  - At-rest encryption for database disks (offered by cloud provider)
- **Input Validation**
  - Schema validation on request bodies using a library like Zod
- **Secrets Management**
  - Environment variables (`.env`) for JWT secrets, database credentials, API keys
- **Audit Logs**
  - Record critical operations (bill generation, payments, user role changes)
- **Compliance**
  - Follow local data privacy rules for taxpayer information

## 8. Monitoring and Maintenance

To keep the system healthy and up-to-date, we use several tools and practices.

- **Monitoring**
  - Prometheus + Grafana or Datadog for metrics (CPU, memory, response times)
  - Application logs shipped to Elasticsearch or a managed logging service
- **Alerts**
  - Set up alerts for high error rates, slow responses, or database connection issues
- **Maintenance**
  - Scheduled database backups (daily full, hourly incremental)
  - Automated tests (unit tests for tax engine, integration tests for endpoints)
  - Dependency updates via automated tools (Dependabot)

## 9. Conclusion and Overall Backend Summary

The backend of this PBB-P2 system is built on modern, proven technologies designed for reliability, security, and performance. By combining Next.js API Routes with PostgreSQL (and PostGIS), Drizzle ORM, and Docker, we have a solid platform that:

- Scales horizontally behind a load balancer
- Keeps data safe with RBAC and encryption
- Delivers fast responses via caching and SSR
- Integrates easily with external services like Dukcapil and payment gateways

As we move forward, we can evolve this setup into a dedicated NestJS microservice architecture, add advanced analytics, and further optimize performance. This backend foundation aligns with our project goals of creating a transparent, efficient, and user-friendly tax management platform for Mamberamo Raya.