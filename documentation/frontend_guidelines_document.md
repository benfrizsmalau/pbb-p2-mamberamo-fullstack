# Frontend Guideline Document

This document provides a clear overview of the frontend setup for the PBB-P2 Mamberamo Raya application. It covers architecture, design principles, styling, component structure, state management, routing, performance, testing, and a final summary. By following these guidelines, anyone on the team—regardless of technical background—can understand and work with the frontend.

## 1. Frontend Architecture

### Frameworks and Libraries
- **Next.js 15 (App Router)**: Our main framework for building pages, routes, and API endpoints in one unified project.
- **React & TypeScript**: Component-based UI with strong type safety, making code easier to read and less prone to errors.
- **Tailwind CSS & shadcn/ui**: Utility-first styling (Tailwind), plus a ready-made component library (shadcn/ui) for buttons, cards, tables, form inputs, and more.

### Scalability, Maintainability, Performance
- **Server-Side Rendering (SSR) & Static Generation**: Public pages (tax info, landing pages) use SSR/Static for SEO and fast loading.
- **App Router Layouts**: Logical grouping of WP Portal and Admin Portal under separate layouts helps the app grow without becoming tangled.
- **Type-Driven Development**: TypeScript + Drizzle ORM ensure our data models match across database, API, and UI.
- **Modular Folder Structure**: We separate `components/`, `app/`, `db/`, and `lib/` so each concern lives in its own place.

## 2. Design Principles

1. **Usability**: Keep interactions simple. Clear labels, straightforward workflows for tax payments and data entry.
2. **Accessibility**: All UI elements meet WCAG standards—proper color contrast, keyboard navigation, and screen-reader support.
3. **Responsiveness**: Layouts adapt seamlessly from mobile to desktop.
4. **Consistency**: Reuse UI components for a familiar experience across portals.

How we apply them:
- Form inputs have clear error messages and focus states.
- Buttons and links use consistent padding, icons, and hover effects.
- Responsive grids and flex layouts in Tailwind handle small to large screens.

## 3. Styling and Theming

### CSS Methodology
- **Utility-First (Tailwind CSS)**: We write classes directly in JSX for quick, consistent styling.
- **Component Styles**: When a component needs more complexity, we wrap Tailwind classes in a dedicated `.ts` or `.tsx` file.

### Theming
- A central theme file (`styles/theme.ts`) defines colors, spacing, and typography scales.
- Global imports in `app/layout.tsx` ensure the theme applies everywhere.

### Visual Style
- **Design Style**: Modern, flat design with subtle shadows and rounded corners. Inspired by Material Design but simplified.
- **Color Palette**:
  • Primary: #1E40AF (Blue 800)  
  • Secondary: #6366F1 (Indigo 500)  
  • Accent: #10B981 (Emerald 500)  
  • Background: #F9FAFB (Gray 50)  
  • Surface/Card: #FFFFFF (White)  
  • Text Primary: #111827 (Gray 900)  
  • Text Secondary: #6B7280 (Gray 500)  
  • Error: #EF4444 (Red 500)  
  • Warning: #F59E0B (Amber 500)  
  • Info: #3B82F6 (Blue 500)

### Typography
- **Font Family**: Inter (sans-serif) for clarity and readability.
- Font sizes follow a scale (e.g., 1rem, 1.25rem, 1.5rem) defined in Tailwind’s config.

## 4. Component Structure

- **Atomic Components**: Basic building blocks in `components/ui/` (Button, Input, Card, Table).
- **Feature Components**: Composed from atomic pieces in `components/pbb/` (SPPTViewer, PaymentForm).
- **Page Components**: Under `app/wp-portal/` and `app/admin-portal/`, using layout files for consistent headers, sidebars, and footers.

Why it matters:
- **Reusability**: One Button style works everywhere.
- **Maintainability**: Changes in a single component update all usages.
- **Clarity**: New team members see a clear pattern for adding features.

## 5. State Management

- **Authentication State**: React Context (`AuthContext`) holds user info, tokens, and roles.
- **Server State**: We use SWR (Stale-While-Revalidate) for fetching and caching API data (e.g., tax records, dashboards).
- **Local UI State**: Component-level state with React’s `useState` or `useReducer` for forms, toggles, and modals.

State flow example:
1. User logs in ➔ AuthContext updates.
2. Protected pages check AuthContext and redirect if unauthorized.
3. Dashboard data fetched with SWR ➔ cached and auto-updated.

## 6. Routing and Navigation

- **Next.js App Router**: File-based routing under `app/`.
  • `app/wp-portal/` for taxpayer views.  
  • `app/admin-portal/` for admin views.  
  • `app/api/` handles server routes (auth, payments, Dukcapil integration).
- **Layout Routes**: Shared layouts (`app/layout.tsx`, `app/wp-portal/layout.tsx`, `app/admin-portal/layout.tsx`) wrap pages in consistent navbars and footers.
- **Route Guards**: Middleware or client-side checks redirect users if they lack proper roles.

## 7. Performance Optimization

- **Code Splitting**: Dynamic imports (`next/dynamic`) for large components (e.g., maps, charts).
- **Lazy Loading**: Images and non-critical UI elements load as they enter the viewport.
- **Asset Optimization**: Tailwind CSS is purged of unused classes in production; SVG icons are inlined as components.
- **Caching & CDN**: Static assets served from a CDN; API responses cached by SWR and HTTP headers.
- **Server Rendering**: Critical pages SSR/ISR for fast first-load.

## 8. Testing and Quality Assurance

- **Unit Tests**: Jest + React Testing Library for component logic and rendering.  
  • Test form validation, button clicks, and utility functions like the tax calculator.
- **Integration Tests**: Combine SWR data fetching with component rendering to ensure end-to-end logic within the frontend.
- **End-to-End Tests**: Cypress for user flows like sign-up, login, dashboard view, and payment simulation.
- **Linting & Formatting**: ESLint (with a shared config) and Prettier enforce code style and catch mistakes early.
- **Type Checking**: `tsc --noEmit` runs in CI to prevent type errors from merging.

## 9. Conclusion and Overall Frontend Summary

This frontend setup balances a modern developer experience with user-friendly, accessible interfaces. By leveraging Next.js 15, React, TypeScript, Tailwind CSS, and shadcn/ui, we achieve a scalable, maintainable, and high-performance application. Our component-based structure, clear design principles, and robust state and routing strategies ensure a smooth workflow for both taxpayers and administrators. Performance optimizations and a thorough testing strategy guarantee reliability in production. Follow this guideline as the single source of truth for any new feature or update in the PBB-P2 Mamberamo Raya frontend.