# ALCAR ALPHA - Premium Content Management Platform

## Overview

ALCAR ALPHA is a modern membership platform built with React and Node.js that provides premium content management, user subscriptions, and real-time social features. The platform features a freemium model where users can access free content or upgrade to premium subscriptions for exclusive materials. It includes a comprehensive admin dashboard for content and user management, real-time notifications via WebSocket, file storage integration with Google Cloud Storage, custom authentication system, and MercadoPago payment integration supporting PIX and credit card payments.

## Recent Changes (August 2025)

- **Landing Page Redesign**: Implemented modern Apple-style design with scroll effects and responsive mobile layout
- **Authentication Flow**: Created comprehensive auth page with login/registration forms and fixed navigation routing issues
- **Plan Selection System**: Added persistent plan selection using sessionStorage with automatic post-login redirection to subscription page
- **Payment Integration**: Successfully configured MercadoPago payment system with PIX and credit card support - PIX payments working with 5% discount
- **Navigation Fixes**: Resolved 404 errors on "Começar Agora" buttons and infinite loop issues on subscription page
- **Payment Processing**: Fixed webhook integration and payment creation - PIX QR codes generating correctly
- **Mobile Optimization Complete**: Comprehensive mobile experience improvements including responsive sidebar, search functionality, and post image display system
- **Post Image System**: Implemented robust image extraction system that displays the first image found in post content or featured images
- **Responsive Navigation**: Fixed sidebar behavior for desktop (always visible) and mobile (overlay with outside-click closing)
- **Search Enhancement**: Added functional search with toast feedback and proper mobile/desktop button handling
- **Landing Page Header**: Added fixed header with official Alcar logo and login button for existing members with smooth scroll-hide animation
- **Like Button Color Fix**: Changed all like buttons from pink to red (text-red-500) for better visual consistency
- **Real-time Counters**: Fixed display of like and comment counts on both post cards and detail pages using actual database values
- **OAuth Integration**: Implemented Google OAuth authentication with dynamic callback URL configuration
- **Auth Page Redesign**: Updated color palette from cyan to blue/purple theme for consistency across all pages
- **OAuth Buttons**: Added "Continuar com Google" buttons to both login and registration forms
- **Domain Migration Ready**: Created comprehensive documentation and flexible configuration for easy domain migration
- **Production Setup**: Configured dynamic OAuth callback URLs that adapt to environment (Replit/Custom Domain)
- **Admin Account**: Created admin account with email: admin@alcaralpha.com | password: Alcar2025!
- **Admin File Upload**: Removed file size limits for administrators - admins can upload files of any size
- **Post Publishing Fix**: Fixed critical issue where posts were created as unpublished by default - changed schema default from `isPublished = false` to `true`

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Routing**: Wouter for client-side routing with protected routes based on authentication status
- **UI Components**: shadcn/ui component library built on Radix UI primitives with Tailwind CSS
- **State Management**: TanStack Query (React Query) for server state management with custom query client
- **Styling**: Tailwind CSS with custom CSS variables for theming, featuring a dark navy blue color scheme with glass morphism effects
- **Real-time Features**: WebSocket integration for live notifications and updates

### Backend Architecture
- **Framework**: Express.js with TypeScript running on Node.js
- **Authentication**: Replit Auth integration using OpenID Connect with Passport.js
- **Session Management**: Express sessions stored in PostgreSQL using connect-pg-simple
- **API Design**: RESTful API with WebSocket support for real-time features
- **Middleware**: Custom logging, error handling, and authentication middleware

### Data Storage Solutions
- **Database**: PostgreSQL with Neon serverless driver
- **ORM**: Drizzle ORM for type-safe database operations with schema validation using Zod
- **File Storage**: Google Cloud Storage integration for media and file uploads via Uppy
- **Session Storage**: PostgreSQL table for session persistence

### Database Schema Design
- **Users**: Support for free, premium, and admin user types with subscription tracking
- **Content Organization**: Posts with categories, comments, and likes system
- **Premium Features**: Category-based premium content gating
- **Activity Tracking**: User activity logging and notification system
- **Hierarchical Categories**: Support for nested content categories

### Authentication and Authorization
- **Authentication Provider**: Replit Auth with OIDC integration
- **Session Management**: Secure HTTP-only cookies with PostgreSQL session store
- **Authorization Levels**: Role-based access control (free, premium, admin)
- **Route Protection**: Middleware-based route protection for API endpoints and frontend pages

### Real-time Communication
- **WebSocket Server**: Integrated WebSocket server for real-time notifications
- **Connection Management**: User-specific WebSocket connection mapping
- **Broadcasting**: Support for targeted user notifications and global announcements
- **Message Types**: Structured message system for notifications, posts, and system updates

## External Dependencies

### Core Framework Dependencies
- **@neondatabase/serverless**: Serverless PostgreSQL driver for Neon database
- **drizzle-orm**: Type-safe ORM with PostgreSQL dialect
- **@tanstack/react-query**: Server state management and caching
- **express**: Web application framework for Node.js
- **passport**: Authentication middleware with OpenID Connect strategy

### UI and Styling
- **@radix-ui/***: Comprehensive set of unstyled, accessible UI components
- **tailwindcss**: Utility-first CSS framework with custom configuration
- **lucide-react**: Icon library for consistent iconography
- **class-variance-authority**: Type-safe CSS class variants

### Authentication and Security
- **openid-client**: OpenID Connect client implementation
- **express-session**: Session middleware with PostgreSQL store
- **connect-pg-simple**: PostgreSQL session store adapter

### File Upload and Storage
- **@google-cloud/storage**: Google Cloud Storage client library
- **@uppy/core**: Modern file uploader with multiple UI components
- **@uppy/aws-s3**: S3-compatible upload adapter

### Development and Build Tools
- **vite**: Fast build tool and development server
- **typescript**: Type safety and enhanced developer experience
- **esbuild**: Fast JavaScript bundler for production builds
- **tsx**: TypeScript execution environment for development

### Real-time and Communication
- **ws**: WebSocket library for real-time communication
- **memoizee**: Function memoization for performance optimization

### Form Handling and Validation
- **react-hook-form**: Performant forms with minimal re-renders
- **@hookform/resolvers**: Validation resolvers for various schema libraries
- **zod**: TypeScript-first schema validation library