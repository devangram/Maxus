# Maxus Cake - Restaurant & Cake Studio Web App

## Overview

Maxus is a premium restaurant and cake studio web application featuring a table reservation system. The app allows customers to browse the menu, reserve tables, and receive email confirmations. Administrators can view and manage all reservations through a dedicated dashboard.

The application follows a monorepo structure with a React frontend, Express backend, and PostgreSQL database. It emphasizes a minimal, elegant design with a soft pink and white color palette.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Animations**: Framer Motion for page transitions
- **Form Handling**: React Hook Form with Zod validation
- **Build Tool**: Vite

The frontend is located in the `client/` directory with the following structure:
- `src/pages/` - Route components (Home, Menu, Reserve, Auth, Admin)
- `src/components/ui/` - Reusable shadcn/ui components
- `src/components/layout/` - Navbar and Footer
- `src/hooks/` - Custom hooks for auth, reservations, and utilities
- `src/lib/` - Query client and utility functions

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Database ORM**: Drizzle ORM with PostgreSQL
- **Authentication**: Passport.js with local strategy (session-based)
- **Password Hashing**: Node.js crypto (scrypt)
- **Email**: Nodemailer for reservation confirmations
- **Session Store**: Express session (memory store in development)

The backend is located in the `server/` directory:
- `index.ts` - Express app setup and middleware
- `routes.ts` - API route definitions
- `auth.ts` - Passport authentication configuration
- `storage.ts` - Database operations layer
- `db.ts` - Drizzle database connection
- `vite.ts` - Vite dev server integration
- `static.ts` - Production static file serving

### Shared Code
The `shared/` directory contains code used by both frontend and backend:
- `schema.ts` - Drizzle database schema and Zod validation schemas
- `routes.ts` - API route definitions with type-safe contracts

### Database Schema
Two main tables defined in `shared/schema.ts`:
- **users** - User accounts with id, username (email), password, role, name
- **reservations** - Table reservations with id, name, phone, email, date, time, guests, message, createdAt

### API Structure
Routes defined in `shared/routes.ts`:
- `POST /api/register` - User registration
- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /api/user` - Get current user
- `POST /api/reservations` - Create reservation
- `GET /api/reservations` - List all reservations (admin only)

### Build System
- Development: Vite dev server with HMR proxied through Express
- Production: Vite builds frontend to `dist/public`, esbuild bundles server to `dist/index.cjs`
- Build script in `script/build.ts`

## External Dependencies

### Database
- **PostgreSQL** - Primary database via `DATABASE_URL` environment variable
- **Drizzle Kit** - Database migrations with `npm run db:push`

### Email Service
- **Nodemailer** - Gmail SMTP for sending reservation confirmations
- Required environment variables: `EMAIL_USER`, `EMAIL_PASS`

### Session Management
- `SESSION_SECRET` environment variable for session encryption
- Uses memory store by default (configure `connect-pg-simple` for production)

### Third-Party UI Libraries
- **Radix UI** - Accessible component primitives
- **shadcn/ui** - Pre-styled component library (new-york style)
- **Lucide React** - Icon library
- **Embla Carousel** - Carousel functionality
- **Vaul** - Drawer component
- **React Day Picker** - Calendar component

### Fonts
- **Meddon** - Display/heading font (decorative cursive)
- **Inter** - Body text font (loaded via Google Fonts)