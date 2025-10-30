# ARK OneCall - Service Marketplace Platform

## Overview

ARK OneCall is a service marketplace platform designed for the Indian market, connecting users with local service providers across multiple categories including Home Services, Transport, Digital Services, Finance, Education, and Personal services. The platform enables users to discover and book services, workers to register and receive payments, and administrators to manage the entire ecosystem.

The application follows a modern full-stack architecture with React frontend, Express backend, and PostgreSQL database, specifically tailored for India's mobile-first market with culturally resonant design inspired by successful Indian platforms like Urban Company, Swiggy, and Zomato.

## Recent Changes

**October 28, 2025 - Auto Earning System & WhatsApp Alerts**
- ✅ **Earning Transactions Table**: Added `earning_transactions` table for tracking all platform earnings
- ✅ **Auto Earning Service**: Created automatic commission calculation system
  - 15% booking commission for workers (auto-credited to wallet)
  - ₹50 referral bonus for new users
  - ₹100 referral bonus for new workers
  - ₹10 commission per loan application click
  - ₹2 commission per ad click
- ✅ **WhatsApp Notification Service**: Twilio-based WhatsApp alerts
  - Booking confirmation messages
  - Worker assignment notifications
  - Earning credit alerts
  - Referral bonus notifications
- ✅ **API Endpoints Added**:
  - POST `/api/admin/bookings/:id/credit-commission` - Credit worker commission
  - POST `/api/admin/credit-referral-bonus` - Credit referral bonus
  - GET `/api/earnings/:entityType/:entityId` - Get earning summary
  - POST `/api/whatsapp/booking-confirmation` - Send booking confirmation
  - POST `/api/whatsapp/worker-assignment` - Send worker assignment alert
  - GET `/api/whatsapp/status` - Check WhatsApp service status
- ⚠️ **Twilio Integration Note**: User dismissed Replit's Twilio connector. For WhatsApp alerts to work, manually set these environment secrets:
  - `TWILIO_ACCOUNT_SID`
  - `TWILIO_AUTH_TOKEN`
  - `TWILIO_PHONE_NUMBER` (WhatsApp-enabled number)
  - Without these credentials, WhatsApp service will log warnings but won't send actual messages

**October 28, 2025 - Enhanced ServiceCard with Lazy Loading**
- ✅ **Image Lazy Loading**: Added blur-to-clear transition effects on service cards
- ✅ **Category Placeholders**: Created SVG placeholders for all service categories
- ✅ **Fixed Footer**: Removed nested anchor tags causing DOM validation warnings

**October 28, 2025 - Premium UI Transformation (Flipkart-Style)**
- ✅ **Blue-Orange-Gold Theme**: Complete color system overhaul with premium Flipkart-inspired palette
  - Light blue gradient header (#4FC3F7 → #0288D1)
  - Vibrant orange-gold buttons and accents (#FF9800 + #FFD54F)
  - White backgrounds with light grey-blue cards (#F7F9FC)
  - Navy blue text for headings (#0D47A1)
- ✅ **Redesigned Header**: Premium blue gradient with shadow, white navigation, orange-gold Sign Up button, mobile-responsive sheet menu
- ✅ **Offer Carousel Component**: Auto-rotating banner carousel with blue gradients, orange-gold CTAs, navigation arrows, responsive design, ads API integration
- ✅ **Enhanced Celebration Intro**: Blue gradient background, gold Lucide icons (PartyPopper, Gift, Star, Zap), premium spring animations, confetti effects
- ✅ **Custom CSS Utilities**: Premium button styles, card hover effects, gradient helpers, slide/fade/bounce animations
- ✅ **Home Page Integration**: Carousel placement, gradient backgrounds, animated sections
- ✅ **Code Quality**: Fixed nested anchor warnings, removed emoji violations, compliant shadcn Button usage
- ✅ **Architect Approved**: Full compliance with design guidelines, ready for deployment

**October 28, 2025 - ARK OneCall Bharat Premium Edition - Full Deployment**
- ✅ **Celebration Intro Animation**: Confetti animation with balloons, ribbons, sparkles on first visit
- ✅ **Multi-language Support**: Full Hindi + English translation system with language toggle
- ✅ **Customer Support**: WhatsApp integration + IVR call redirect stub with floating widget
- ✅ **Ads & Offers System**: Complete banner management with admin CRUD and frontend display
- ✅ **Worker KYC Enhancement**: Added Aadhaar, PAN, bank account, IFSC, earnings wallet fields
- ✅ **Referral Logs Tracking**: Complete system for tracking referrals and bonuses
- ✅ **Finance Services**: Verified as referral-only (price: 0) - Loans, Credit Cards, Insurance
- ✅ **Razorpay Integration**: Sandbox mode configured, ready for test payments
- ✅ **Security**: Bcrypt password encryption, session handling, admin token authentication
- ✅ **Zod Validation**: Added to all admin routes including ads CRUD operations

**Database Additions:**
- `ads` table: title, description, imageUrl, linkUrl, category, isActive, priority, created, expiresAt
- `workers` table: aadhaarNumber, panNumber, bankAccountNumber, ifscCode, kycStatus, earningsWallet
- `referral_logs` table: referrerCode, refereeCode, refereeType, bonusAmount, created, status

**Search & Reviews System (Previously Completed):**
- End-to-end testing completed with bug fixes
- Duplicate review prevention working correctly
- Enhanced server-side logging for review flow

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Tooling**
- React 18+ with TypeScript for type-safe component development
- Vite as the build tool for fast development and optimized production builds
- Wouter for lightweight client-side routing
- TanStack Query (React Query) for server state management with infinite stale time

**UI Component System**
- Shadcn/ui component library built on Radix UI primitives
- Tailwind CSS for utility-first styling with custom design tokens
- Custom theme system supporting light/dark modes via CSS variables
- Mobile-first responsive design with breakpoint system (md: 768px, lg: 1024px, xl: 1280px)

**Design System**
- Typography: Inter/DM Sans (primary), Poppins (accents)
- Color palette using HSL values with CSS custom properties
- Spacing units: 4, 6, 8, 12, 16, 20 (Tailwind scale)
- Grid layouts: 1-6 columns depending on viewport and content type
- Custom elevation system using hover/active states with opacity overlays

**State Management**
- React Hook Form with Zod validation for form handling
- TanStack Query for API data fetching and caching
- Local component state via React hooks
- Toast notifications for user feedback

### Backend Architecture

**Server Framework**
- Express.js with TypeScript for REST API
- Middleware chain: JSON parsing, URL encoding, request logging with duration tracking
- Custom error handling and response formatting

**API Design**
- RESTful endpoints organized by resource type
- Consistent response format with error handling
- Query parameter support for filtering and authentication
- Token-based admin authentication

**Key API Endpoints**
- `/api/services` - Service catalog management
- `/api/register-worker` - Worker registration with payment flow
- `/api/bookings` - Service booking management (GET all, POST create)
- `/api/bookings/:bookingId/assign-worker` - PATCH assign worker to booking (admin only)
- `/api/bookings/:bookingId/status` - PATCH update booking status (admin only)
- `/api/wallets` - User wallet and referral system
- `/api/workers`, `/api/users`, `/api/feedback` - Resource management with admin token protection
- `/api/worker-availability/:workerId` - Worker availability CRUD operations (GET all slots, POST create, PATCH update, DELETE remove)
- `/api/available-workers` - Filter workers by date/time availability using Zeller's congruence algorithm for timezone-agnostic day-of-week calculation

### Data Layer

**Database**
- PostgreSQL via Neon serverless driver
- Drizzle ORM for type-safe database queries and migrations
- Schema-first approach with Zod validation layer

**Database Schema**
- `services` - Service catalog (id, name, category, description, price)
- `workers` - Worker profiles with payment tracking (id, name, phone, city, skills, referral codes, payment status, Razorpay order/payment IDs)
- `users` - User accounts with wallet balance and referral system (id, name, phone, password, city, wallet, referral codes)
- `wallets` - Wallet transaction history (code, type, balance)
- `bookings` - Service bookings (id, service details, user phone, scheduling info, location)
- `feedback` - User feedback and ratings
- `worker_availability` - Worker availability schedule (id, workerId with foreign key to workers, dayOfWeek, startTime, endTime, isActive)

**Storage Interface**
- Abstract storage interface (IStorage) for database operations
- Separation between insert schemas and select types
- Phone numbers used as unique identifiers for users and workers

### External Dependencies

**Payment Integration**
- Razorpay payment gateway for worker registration fees and service payments
- Environment variables for API credentials (RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET)
- Order creation, payment verification, and signature validation
- Payment status tracking (pending, verified)

**Session Management & User Authentication**
- PostgreSQL session store via connect-pg-simple with automatic session table creation
- Session-based authentication for users (30-day cookie, httpOnly, secure in production)
- Bcrypt password hashing (10 rounds) for secure user credentials
- User authentication endpoints:
  - POST /api/auth/signup - Register new user with password
  - POST /api/auth/login - Login with phone and password
  - POST /api/auth/logout - Destroy session
  - GET /api/auth/me - Get current logged-in user (protected)
- Token-based admin authentication (separate from user auth)
- Zod validation schemas for auth requests (loginSchema, signupSchema)
- Required SESSION_SECRET environment variable for security
- TanStack Query with credentials: 'include' for cookie-based auth

**Development Tools**
- Replit-specific plugins for development (runtime error overlay, cartographer, dev banner)
- ESBuild for production bundling
- TSX for TypeScript execution in development
- Drizzle Kit for database migrations

**Font & Asset Delivery**
- Google Fonts for typography (Inter, DM Sans, Poppins, Architects Daughter, Fira Code, Geist Mono)
- Static asset serving from public directory

**Admin Authentication**
- Environment-based admin credentials (ADMIN_TOKEN, ADMIN_USER, ADMIN_PASS)
- Token-based access control for administrative endpoints

**Referral System**
- Auto-generated referral codes (3-letter prefix + 4-digit number)
- Wallet bonus tracking for referrals
- Referral relationship tracking between users and workers