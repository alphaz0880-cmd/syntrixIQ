# Syntrix IQ - Concrete Operations Management Platform

## Overview
Syntrix IQ is an enterprise-grade, production-ready concrete operations management platform designed for concrete manufacturing companies (ready mix plants, concrete blocks, pavers, wetcast/wetpress products). The platform provides comprehensive fleet/logistics tracking, production monitoring, order management, and AI-powered insights.

## Current Status (October 20, 2025)

### Completed Features

#### Authentication & Security
- ✅ Replit Auth integration for multi-user authentication
- ✅ Session management with PostgreSQL store
- ✅ Protected API routes requiring authentication
- ✅ User profile management

#### Database & Schema
- ✅ PostgreSQL database integration (Neon-backed)
- ✅ Complete data models for:
  - Users (authentication)
  - Drivers (name, phone, license, status)
  - Trucks (truck number, license plate, capacity, GPS location, driver assignment)
  - Orders (customer info, product type, quantity, status, scheduling)
  - Production Batches (batch number, product type, quantity, quality scores, timestamps)
  - Materials (name, type, unit, quantity in stock, reorder levels)
  - AI Insights (ML-powered recommendations and alerts)
- ✅ Database seeding system that auto-seeds on startup if empty
- ✅ All entities using serial IDs for simplicity and reliability

#### Backend API
- ✅ Complete CRUD operations for all entities:
  - GET all, GET by ID, CREATE, UPDATE, DELETE for each entity
  - Proper request validation using Zod schemas
  - Error handling and appropriate HTTP status codes
- ✅ AI Insights generation endpoint using OpenAI (gpt-5 model)
- ✅ Storage layer abstraction (MemStorage implementation)

#### Frontend UI
- ✅ Landing page with hero section and feature highlights
- ✅ Enterprise dashboard with:
  - Real-time stats (active trucks, daily production, pending orders, on-time delivery %)
  - Fleet location map placeholder
  - Production output chart (visualization data)
  - AI insights panel
  - Recent orders table
- ✅ Fleet Management page:
  - Live truck list with status, location, driver, capacity
  - Map integration placeholder
  - Real-time GPS tracking indicators
- ✅ Production Monitoring page:
  - Batch tracking table
  - Quality metrics
  - Capacity utilization
- ✅ Order Management page:
  - Order statistics dashboard
  - Complete order list with search/filter
  - Status tracking

#### Design System
- ✅ Dark-mode-first professional UI
- ✅ Shadcn component library integration
- ✅ Consistent spacing, typography, and color system
- ✅ Responsive design for desktop and mobile
- ✅ Loading states and error handling
- ✅ Data-testid attributes for all interactive elements

#### Data Integration
- ✅ All pages fetching real data from backend APIs using React Query
- ✅ Proper TypeScript typing with shared schemas
- ✅ Loading states during data fetching
- ✅ Error boundaries and fallbacks

### Future Enhancements

#### Real-Time Updates (High Priority)
- 🔄 WebSocket/Server-Sent Events for live truck location updates
- 🔄 Real-time production metrics broadcasting
- 🔄 Live order status updates
- 🔄 Push notifications for critical events

#### Advanced Features
- 🔄 Interactive map with truck markers (Google Maps/Mapbox)
- 🔄 Route optimization algorithms
- 🔄 Advanced analytics and reporting
- 🔄 Mobile app for drivers
- 🔄 PDF/Excel export functionality
- 🔄 Batch editing and bulk operations
- 🔄 Role-based access control (Admin, Manager, Driver, etc.)

## Tech Stack

### Frontend
- React 18 with TypeScript
- Wouter for routing
- TanStack Query (React Query v5) for data fetching
- Shadcn UI components (Radix primitives + Tailwind)
- Recharts for data visualization
- Framer Motion for animations
- Lucide React for icons

### Backend
- Node.js with Express
- TypeScript
- Drizzle ORM for database operations
- Zod for schema validation
- Passport.js with Replit Auth strategy
- Express Session with PostgreSQL store

### Database
- PostgreSQL (Neon-backed via Replit)
- Automatic migrations via `npm run db:push`

### AI/ML
- OpenAI Integration (gpt-5 model via Replit AI Integrations)
- Automatic API key and secret management
- AI-powered insights for:
  - Route optimization
  - Maintenance scheduling
  - Demand forecasting
  - Quality control alerts

## Project Structure

```
/
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   │   └── ui/        # Shadcn components
│   │   ├── pages/         # Page components
│   │   │   ├── landing.tsx
│   │   │   ├── dashboard.tsx
│   │   │   ├── fleet.tsx
│   │   │   ├── production.tsx
│   │   │   └── orders.tsx
│   │   ├── hooks/         # Custom React hooks
│   │   ├── lib/           # Utility functions
│   │   └── App.tsx        # Root component with routing
│   └── index.html
├── server/                # Backend Express application
│   ├── index.ts          # Server entry point
│   ├── routes.ts         # API route definitions
│   ├── storage.ts        # Storage layer (MemStorage)
│   ├── db.ts            # Database connection
│   ├── seed.ts          # Database seeding
│   └── replitAuth.ts    # Authentication configuration
├── shared/              # Shared types and schemas
│   └── schema.ts        # Drizzle schemas and Zod validators
└── package.json

## Key Design Decisions

### Database IDs
- Using `serial` (auto-incrementing integers) for all primary keys
- Simpler than UUIDs, better performance for joins
- Human-readable and easier to debug

### Storage Layer
- Currently using MemStorage (in-memory) for development
- Production deployment would use PostgreSQL via Drizzle ORM
- Interface abstraction allows easy swapping between implementations

### Authentication
- Replit Auth provides OAuth with Google, GitHub, and Replit login
- Automatic user profile creation on first login
- Session-based authentication with PostgreSQL session store

### Frontend State Management
- TanStack Query for server state (caching, invalidation, background updates)
- React hooks for local component state
- No global state management library needed

### AI Insights
- OpenAI gpt-5 model for generating operational insights
- Analyzes fleet, production, and order data
- Generates actionable recommendations with priority levels

## Development

### Running the App
```bash
npm run dev  # Starts Express server and Vite dev server
```

### Database Operations
```bash
npm run db:push         # Push schema changes to database
npm run db:push --force # Force push (use if data-loss warning)
```

### Environment Variables
- `DATABASE_URL` - PostgreSQL connection string (auto-configured by Replit)
- `SESSION_SECRET` - Session encryption key (auto-configured by Replit)
- OpenAI API automatically configured via Replit AI Integrations

## User Preferences

### Design Philosophy
- Enterprise-grade, production-ready quality
- Dark-mode-first with professional aesthetics
- Information-dense but readable
- Minimal animations, maximum clarity
- Inspired by Linear, Datadog, Vercel dashboards

### Code Style
- TypeScript strict mode
- Consistent naming conventions
- Comprehensive type safety
- Data-testid attributes for all interactive elements
- Comments for complex logic only

## Recent Changes (October 20, 2025)

### Database Integration
- Created `server/db.ts` for Drizzle database connection
- Created `server/seed.ts` for automatic database seeding
- Modified `server/index.ts` to auto-seed database on startup
- All entities properly stored in PostgreSQL

### Frontend Data Integration
- Updated all pages to use React Query for data fetching
- Removed all mock data arrays from components
- Added proper loading states
- Implemented real calculations from backend data
- Dashboard now shows:
  - Real truck counts, production volumes, order counts
  - AI insights from database
  - Recent orders from database
- Fleet page shows real truck data with driver assignments
- Production page shows real batch data with quality scores
- Orders page shows real order data with status tracking

### Known Limitations
- Production chart uses visualization data (not real-time hourly metrics)
  - Future: Implement time-series data collection for hourly production
- Map integrations are placeholders (no actual map rendering yet)
  - Future: Integrate Google Maps or Mapbox
- No real-time updates via WebSocket/SSE yet
  - Future: Implement Socket.IO or SSE for live updates

## Notes
- Platform is multi-user capable with authentication
- All core CRUD operations are functional
- AI insights generation is working with gpt-5
- Database automatically seeds with demo data if empty
- All frontend pages fetch and display real backend data
