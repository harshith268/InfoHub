# InfoHub - Replit Agent Guide

## Overview

InfoHub is a modern single-page application (SPA) that provides three core utilities: real-time weather information, currency conversion (INR to USD/EUR), and motivational quotes. Built as a technical demonstration of full-stack proficiency, the application emphasizes clean architecture, modern web standards, and excellent user experience.

**Tech Stack:**
- Frontend: React with TypeScript, Vite build system
- UI Framework: Shadcn/ui (Radix UI primitives) with Tailwind CSS
- Backend: Express.js with TypeScript
- State Management: TanStack Query (React Query)
- Database: Drizzle ORM configured for PostgreSQL (via Neon serverless)
- Styling: Tailwind CSS with custom design tokens

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Component-Based Design Pattern**
The application uses a modular React component architecture with clear separation of concerns. Three main feature modules (Weather, Currency, Quote) are implemented as independent components that can be easily maintained and tested.

- **Rationale:** Enables code reusability, simplified testing, and independent feature development
- **Alternative Considered:** Monolithic component structure would be simpler but less maintainable
- **Trade-offs:** Slightly more files to manage, but significantly better organization and scalability

**Tab-Based Navigation**
Navigation is implemented using a custom tab system rather than client-side routing (despite wouter being available). The Home component manages active tab state and conditionally renders feature modules.

- **Rationale:** For a three-module utility app, tabs provide better UX than separate routes with minimal state management overhead
- **Benefits:** Instant switching, no page reloads, simpler state management
- **Drawback:** No deep-linking to specific modules (acceptable for this use case)

**State Management Strategy**
TanStack Query handles all server state (API responses, caching, refetching), while local component state (useState) manages UI interactions like active tabs and form inputs.

- **Rationale:** Separates concerns between server data and UI state, provides automatic caching and background updates
- **Benefits:** Simplified data fetching, built-in loading/error states, automatic refetching
- **Configuration:** Queries are set to never automatically refetch (staleTime: Infinity) to avoid unnecessary API calls

### Backend Architecture

**Express REST API Design**
The backend provides three simple REST endpoints (`/api/weather`, `/api/currency`, `/api/quote`) that proxy external API calls and handle fallback logic.

- **Rationale:** Keeps API keys secure on the server, allows for response transformation and error handling
- **Structure:** Minimal middleware stack with JSON parsing and request logging
- **Error Handling:** Each endpoint includes try-catch blocks with fallback responses when external APIs fail

**Proxy Pattern for External APIs**
Rather than calling third-party APIs directly from the client, the Express server acts as a proxy, making external requests and forwarding transformed responses.

- **Benefits:** API key security, unified error handling, ability to cache/transform responses
- **External Dependencies:** OpenWeatherMap API for weather, Quotable API for quotes, currency conversion logic (appears to use static rates or external API)

**Development vs Production Build**
The application uses Vite's middleware mode in development for hot module replacement, and builds to static files for production deployment.

- **Development:** Vite dev server integrated with Express via middleware
- **Production:** Client code pre-built to `dist/public`, Express serves static files

### UI/UX Design System

**Shadcn/ui Component Library**
The app uses Shadcn/ui, which provides unstyled, accessible Radix UI primitives that are fully customizable via Tailwind.

- **Rationale:** Provides high-quality, accessible components without lock-in to a specific design system
- **Configuration:** "New York" style variant with neutral base color, components aliased for easy imports
- **Benefits:** Complete control over styling, excellent accessibility, TypeScript support

**Design Token System**
Custom CSS variables define the entire color system, supporting both light and dark modes through HSL color values.

- **Approach:** Material Design-inspired with modern utility aesthetics
- **Typography:** Inter for UI text, JetBrains Mono for numerical displays (temperature, currency)
- **Spacing:** Consistent Tailwind units (2, 4, 6, 8, 12, 16) for predictable layouts
- **Component Styling:** Elevated cards with shadows, rounded borders, consistent padding

**Responsive Design**
Mobile-first approach with responsive breakpoints for tablets and desktops. Tab navigation adapts to smaller screens while maintaining usability.

- **Breakpoints:** Standard Tailwind breakpoints (sm: 640px, md: 768px, lg: 1024px)
- **Container Strategy:** Max-width containers (max-w-4xl) with responsive horizontal padding

### Database Layer

**Drizzle ORM Configuration**
Drizzle is configured for PostgreSQL (via Neon serverless adapter) with migrations output to `./migrations` directory.

- **Schema Location:** `shared/schema.ts` contains type definitions for weather, currency, and quote responses
- **Current State:** Schema defines Zod validation schemas but no database tables are currently defined
- **Note:** The storage layer (`server/storage.ts`) currently uses in-memory storage with a Map-based implementation rather than actual database persistence

**Type-Safe Schema Definitions**
All API responses are validated using Zod schemas, ensuring type safety across the frontend-backend boundary.

- **Benefits:** Runtime validation, automatic TypeScript type inference, clear API contracts
- **Schemas Defined:** `weatherResponseSchema`, `currencyResponseSchema`, `quoteResponseSchema`

## External Dependencies

### Third-Party Services

**OpenWeatherMap API**
Provides real-time weather data for the Weather module.

- **Authentication:** Requires `OPENWEATHERMAP_API_KEY` environment variable
- **Endpoint Used:** Current weather data API
- **Default Location:** New York (hardcoded for consistent demo behavior)

**Quotable API**
Provides motivational and inspirational quotes.

- **Endpoint:** `https://api.quotable.io/random`
- **Configuration:** Filtered for inspirational/motivational/wisdom/success tags, max 150 characters
- **Fallback Strategy:** Local array of quotes used if API request fails

**Currency Conversion**
Currency conversion appears to be implemented (route defined in server/routes.ts) but the full implementation is not visible in provided files.

- **Conversion Supported:** INR to USD and EUR
- **Implementation:** Likely uses exchange rate API or static conversion rates

### Database Infrastructure

**Neon Serverless PostgreSQL**
Configured via `@neondatabase/serverless` adapter for Drizzle ORM.

- **Connection:** Requires `DATABASE_URL` environment variable
- **Usage:** Currently minimal - storage layer uses in-memory implementation
- **Future Consideration:** Database could store user preferences, cached exchange rates, or quote favorites

### Development Tools

**Replit Plugins**
Development environment includes Replit-specific tooling for enhanced DX.

- **Runtime Error Modal:** Displays runtime errors in development
- **Cartographer:** Code mapping tool (development only)
- **Dev Banner:** Development mode indicator (development only)

### Build and Deployment

**Build Process:**
1. Client: Vite builds React app to `dist/public`
2. Server: esbuild bundles Express server to `dist/index.js`
3. Production: Single Node process serves bundled client and API

**Environment Variables Required:**
- `DATABASE_URL`: PostgreSQL connection string (for future use)
- `OPENWEATHERMAP_API_KEY`: Weather API authentication
- `NODE_ENV`: Environment flag (development/production)