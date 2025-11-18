# Muslim Salah Tracker

## Overview

A modern Islamic prayer tracking application that helps Muslims track their daily five prayers (Salah). The app automatically calculates prayer times based on the user's location and timezone, and allows them to mark prayers as completed. Features include a beautiful dark black and green theme, real-time countdown to next prayer, circular progress tracking, historical calendar views, and customizable prayer time calculation methods.

**Core Purpose:** Enable Muslims to easily track their daily prayer completion with minimal friction while respecting the spiritual nature of worship through a clean, reverent interface.

**Tech Stack:** React (Vite), TypeScript, Express, In-Memory Storage, TanStack Query, shadcn/ui components, Tailwind CSS, Adhan.js (Islamic prayer time calculations)

## Recent Changes

**November 18, 2025** - MVP Complete
- ✅ Implemented complete prayer tracking system with 5 daily prayers (Fajr, Dhuhr, Asr, Maghrib, Isha)
- ✅ Added circular progress indicator showing daily completion percentage
- ✅ Built real-time countdown timer to next prayer with automatic updates
- ✅ Created beautiful dark black and green theme with Islamic aesthetics
- ✅ Integrated Amiri font for prayer names (Arabic-influenced typography)
- ✅ Implemented location settings with IANA timezone support for accurate prayer times worldwide
- ✅ Added calendar history view showing prayer completion patterns by month
- ✅ Fixed timezone handling using Intl.DateTimeFormat for accurate local times
- ✅ Implemented cache invalidation for instant UI updates across all pages
- ✅ Added support for 10+ calculation methods (Muslim World League, Egyptian, Karachi, etc.)
- ✅ Built responsive navigation with bottom tabs on mobile, top navigation on desktop
- ✅ All features tested end-to-end with automated tests - fully functional MVP

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build Tool**
- React with TypeScript for type safety
- Vite as the build tool and dev server
- Client-side routing using Wouter (lightweight alternative to React Router)

**State Management**
- TanStack Query (React Query) for server state management and caching
- No global state library needed - component state and React Query handle all state needs

**UI Component System**
- shadcn/ui components built on Radix UI primitives
- All components use the "New York" style variant
- Design system based on Tailwind CSS with custom configuration
- Component aliases configured via TypeScript paths (@/components, @/lib, etc.)

**Styling Approach**
- Tailwind CSS with custom theme extending base configuration
- Dark mode by default (class-based dark mode strategy)
- Custom color system using HSL values with CSS variables
- Modern dark black and green theme as per design guidelines
- Typography system using Inter (primary) and Amiri (Arabic-influenced accent font) from Google Fonts

**Key Pages**
- Home: Current day prayer times with completion toggles and progress tracking
- History: Calendar view showing prayer completion history by month
- Settings: Location and calculation method configuration
- Navigation: Fixed bottom navigation on mobile, top navigation on desktop

### Backend Architecture

**Server Framework**
- Express.js with TypeScript
- ESM module system (type: "module" in package.json)
- Custom Vite integration for development with HMR support

**API Design**
- RESTful API endpoints under `/api` prefix
- Prayer times calculated server-side using Adhan.js library
- Endpoints:
  - `GET /api/prayer-times/:date?` - Fetch prayer times for a specific date
  - `GET /api/settings` - Retrieve user settings
  - `POST /api/settings` - Update user settings
  - `POST /api/prayer-completions` - Toggle prayer completion status
  - `GET /api/prayer-completions` - Fetch all prayer completion records

**Storage Strategy**
- Interface-based storage abstraction (IStorage) allowing multiple implementations
- In-memory storage (MemStorage) for development/demo
- Designed to support database-backed storage via Drizzle ORM
- Storage layer handles prayer completions and user settings

**Prayer Time Calculations**
- Adhan.js library for accurate Islamic prayer time calculations
- Supports multiple calculation methods (Muslim World League, Egyptian, Karachi, Umm Al-Qura, Dubai, Qatar, Kuwait, etc.)
- Prayer times calculated based on coordinates, IANA timezone, and selected calculation method
- Times formatted using Intl.DateTimeFormat to ensure accuracy across all timezones
- Five daily prayers: Fajr, Dhuhr, Asr, Maghrib, Isha
- Real-time countdown to next prayer with automatic minute-by-minute updates

### Data Storage Solutions

**Storage Implementation**
- **Current:** In-memory storage (MemStorage) for demo and development
- **Schema:** Drizzle ORM schema defined for future PostgreSQL persistence
- Two main data models:
  - `prayer_completions`: Tracks individual prayer completions (date, prayer name, completion status)
  - `user_settings`: Stores user location preferences (coordinates, city, timezone, calculation method)
- Schema defined in TypeScript with Zod validation via drizzle-zod

**Data Validation**
- Zod schemas generated from Drizzle tables for type-safe validation
- Insert schemas omit auto-generated fields (IDs)
- All API endpoints validate requests using Zod schemas before processing

**Migration Path**
- Drizzle Kit configured for future schema migrations
- Ready to switch from MemStorage to PostgreSQL by updating storage implementation
- No code changes needed in routes/controllers when switching storage backends

### Authentication and Authorization

**Current State:** No authentication system implemented
- Single-user application design
- Settings stored in a single record
- No user accounts or login system

**Design Rationale:** Simplifies the MVP while focusing on core prayer tracking functionality. Future iterations could add multi-user support with proper authentication.

### External Dependencies

**Third-Party Services**
- **Neon Database**: Serverless PostgreSQL hosting (@neondatabase/serverless)
- **Google Fonts CDN**: Inter and Amiri font families

**Key NPM Packages**
- **adhan**: Islamic prayer time calculations (v4.4.3)
- **drizzle-orm**: TypeScript ORM for PostgreSQL
- **@tanstack/react-query**: Server state management
- **wouter**: Lightweight client-side routing
- **date-fns**: Date manipulation and formatting
- **@radix-ui/***: Headless UI component primitives (20+ packages)
- **class-variance-authority**: Component variant management
- **tailwind-merge & clsx**: Utility class management

**Development Tools**
- **Vite**: Build tool and dev server
- **tsx**: TypeScript execution for development
- **esbuild**: Production bundling
- **Replit-specific plugins**: Dev banner, error overlay, cartographer (development only)

**API Integration Notes**
- No external API calls currently
- All prayer times calculated server-side using Adhan.js with timezone awareness
- Timezone data embedded in predefined city list (12 major cities worldwide)
- Future consideration: Geolocation API for automatic location detection

## Features Implemented (MVP Complete)

### Core Features ✅
- **Prayer Time Display**: Automatic calculation of all 5 daily prayer times based on location and timezone
- **Completion Tracking**: One-click toggle to mark prayers as complete/incomplete with visual checkmarks
- **Progress Indicator**: Beautiful circular progress ring showing daily completion percentage (X/5 prayers)
- **Next Prayer Countdown**: Real-time countdown showing hours and minutes until next prayer
- **Location Settings**: Support for 12 major cities worldwide with accurate timezones
- **Calculation Methods**: 10+ Islamic calculation methods for different regions/madhabs
- **Prayer History**: Monthly calendar view showing completion patterns and statistics
- **Responsive Design**: Works perfectly on mobile and desktop with adaptive navigation

### Design Excellence ✅
- **Dark Theme**: Modern black background with Islamic green accents (hue: 145°, 65% saturation)
- **Typography**: Inter for UI elements, Amiri (Arabic-influenced serif) for prayer names
- **Islamic Aesthetics**: Respectful, clean, distraction-free interface honoring spiritual practice
- **Accessibility**: High contrast ratios, proper ARIA labels, keyboard navigation support
- **Loading States**: Elegant loading animations and skeleton states
- **Smooth Animations**: Subtle transitions for checkmarks, progress updates, and navigation

### Technical Excellence ✅
- **Type Safety**: Full TypeScript coverage across frontend and backend
- **Cache Management**: React Query with proper invalidation for instant UI updates
- **Timezone Accuracy**: IANA timezone support with Intl.DateTimeFormat for worldwide accuracy
- **Data Persistence**: In-memory storage with interface ready for database migration
- **Error Handling**: Graceful error states and user feedback via toast notifications
- **Test Coverage**: Automated end-to-end tests validating all core user journeys