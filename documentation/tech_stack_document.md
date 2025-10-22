# Tech Stack Document for PBB-P2 Mamberamo Raya Application

This document explains the technology choices for the PBB-P2 (Pajak Bumi dan Bangunan Perdesaan dan Perkotaan) digital platform in clear, everyday language. It covers how each part of the system works and why we picked these tools to build a reliable, user-friendly application.

## 1. Frontend Technologies

Our frontend is what users see and interact with. We chose modern tools to make the interface fast, responsive, and easy to maintain.

- **Next.js 15 (App Router)**
  • Provides server-side rendering (SSR) for faster page loads and better search engine visibility.  
  • Supports file-based routing, so adding new pages is straightforward.
- **React & TypeScript**
  • React lets us build reusable pieces of UI (components) that are easy to test and update.  
  • TypeScript adds type safety, catching errors early and making the code easier to understand.
- **shadcn/ui**
  • A ready-made library of accessible, customizable UI components (Card, Table, Button, etc.).  
  • Speeds up development by providing consistent look-and-feel out of the box.
- **Tailwind CSS**
  • A utility-first styling framework that lets us quickly apply design styles without writing custom CSS.  
  • Ensures responsive design for both desktop and mobile users.

These choices work together to deliver a smooth, modern user experience:
- Fast loading pages thanks to SSR and optimized code bundles.  
- Clean, consistent design powered by shadcn/ui and Tailwind.  
- Reduced bugs and easier maintenance thanks to TypeScript.

## 2. Backend Technologies

The backend handles data storage, business logic, and communication between systems. We picked tools that balance quick delivery with long-term scalability.

- **Next.js API Routes**
  • Built into the Next.js framework, letting us write server-side code alongside our frontend.  
  • Ideal for rapid development of the minimum viable product (MVP).
- **PostgreSQL with PostGIS Extension**
  • A reliable relational database for storing tax records, user data, and payment information.  
  • PostGIS adds geospatial features, enabling mapping and location-based queries.
- **Drizzle ORM**
  • A type-safe layer on top of PostgreSQL that helps prevent database errors.  
  • Generates migrations and enforces consistent data structures.
- **Future-Proof Recommendation: NestJS**
  • For long-term growth, we recommend migrating complex business logic to a dedicated NestJS backend.  
  • NestJS is modular and scalable, making it easier to integrate multiple services (e.g., Dukcapil, payment gateway).

Together, these tools ensure:
- A unified codebase for frontend and basic backend logic.  
- A strong foundation for future growth and external integrations.  
- Clear separation of business rules when moving to NestJS.

## 3. Infrastructure and Deployment

To make deployment reliable and repeatable, we containerized the application and set up standard workflows.

- **Docker & Docker Compose**
  • Encapsulates the application and database into containers, ensuring consistent environments from local dev to production.  
  • Simplifies running services like PostgreSQL with the PostGIS extension.
- **Version Control (Git)**
  • All code is maintained in Git repositories (e.g., GitHub), enabling team collaboration and change tracking.  
  • Branching and pull requests help us review changes before they go live.
- **CI/CD Pipeline (e.g., GitHub Actions)**
  • Automated tests and builds run every time code is pushed, catching issues early.  
  • Automatic deployments to staging or production environments streamline releases.
- **Cloud Hosting**
  • Containers can be deployed to any major cloud provider or national data center.  
  • Scales horizontally by adding more container instances as traffic grows.

These choices make deployment:
- Predictable and consistent across environments.  
- Easy to roll back if something goes wrong.  
- Scalable to handle more users over time.

## 4. Third-Party Integrations

We connect to external services to enrich functionality without building everything from scratch.

- **Authentication Library (Better Auth)**
  • Securely handles user sign-up, sign-in, and session management.  
  • Provides a foundation for Role-Based Access Control (RBAC) across different user roles.
- **Dukcapil API** (National Identity Database)
  • Verifies citizen identity (NIK) in real time during registration.  
  • Ensures accurate, official user data for tax administration.
- **Payment Gateway (Midtrans or Xendit)**
  • Enables online payments via Virtual Accounts and QR codes.  
  • Sends payment notifications through webhooks for automatic reconciliation.

Integrating these services allows us to:
- Offer secure, verified user registration.  
- Support seamless online payments with real-time updates.  
- Focus on core tax logic rather than building identity or payment systems from zero.

## 5. Security and Performance Considerations

We’ve baked in security best practices and performance optimizations to earn user trust and keep the app snappy.

- **Authentication & RBAC**
  • JWT-based sessions managed by the authentication library.  
  • Role-based checks ensure users only access features they’re allowed to see.
- **Environment Variables**
  • Sensitive keys (database credentials, API secrets) stored in `.env` files, never checked into version control.  
  • `.env.example` provides a template for new developers.
- **Data Protection**
  • HTTPS enforced in production for all network traffic.  
  • Database connections secured with SSL and strong passwords.
- **Input Validation & Error Handling**
  • Client-side and server-side checks on all forms to prevent invalid data.  
  • Structured logging and user-friendly error messages (e.g., toast notifications).
- **Performance Tuning**
  • Server-Side Rendering (SSR) in Next.js for faster initial page loads.  
  • Code splitting and lazy loading to reduce bundle sizes.  
  • Database indexing on frequently queried fields (e.g., user ID, tax object ID).

These measures help us:
- Keep user data safe and private.  
- Provide a responsive, low-latency experience.  
- Detect and fix issues quickly through logging and testing.

## 6. Conclusion and Overall Tech Stack Summary

We chose this modern stack to meet the PBB-P2 project goals of transparency, efficiency, and scalability. Here’s a quick recap:

- **Frontend:** Next.js 15, React, TypeScript, shadcn/ui, Tailwind CSS  
- **Backend:** Next.js API Routes, PostgreSQL + PostGIS, Drizzle ORM  
- **Infrastructure:** Docker, Docker Compose, Git, CI/CD (e.g., GitHub Actions), cloud hosting  
- **Integrations:** Better Auth, Dukcapil API, Midtrans/Xendit payment gateway  
- **Security & Performance:** JWT-based RBAC, HTTPS, input validation, SSR, code splitting, database indexing

What sets this stack apart is its balance of rapid initial delivery (Next.js API Routes + Docker) with a clear path to enterprise-grade growth (migrating to NestJS, adding PostGIS, modular service layers). These choices align with your system requirements and ensure a robust, user-friendly tax platform for Mamberamo Raya.

Feel free to reach out with any questions or to dive deeper into any of these technologies!