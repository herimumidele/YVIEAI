# YVIE AI Platform - No-Code AI App Builder for Business

## Project Overview
YVIE AI is a business-focused no-code platform that enables enterprises and businesses to create, customize, and deploy AI applications through an intuitive step-based guided flow. The platform includes marketplace functionality, community features, and user management. The platform is NOT specifically for AI chatbots, image generators, or analytics tools - it supports various business-oriented AI application categories.

## Current Status
- ✅ Frontend UI with proper YVIE AI branding and exact color scheme (#ADD8E6, #DEDEDE, #BEB2B2, #333333, black)
- ✅ **COMPLETED**: Clean, Minimal Dashboard - Only 3 navigators (My App, Marketplace, Community) + Create button
- ✅ **COMPLETED**: Step-Based App Builder - Tutorial → App Basics → Category → Form → Flow & Logic → Publish & Share
- ✅ **COMPLETED**: 6 Business Categories - Consumer/Business/Retail/Information/Financial/Media services
- ✅ **COMPLETED**: Email/Password + Google OAuth Authentication System
- ✅ Database schema with PostgreSQL
- ✅ Basic routing and navigation
- ✅ **COMPLETED**: Business-Focused Landing Page - Clean, futuristic design with exact brand colors
- ✅ Logo implementation with proper aspect ratios
- ✅ **COMPLETED**: Modern Authentication Page - Unified login/signup with professional design
- ✅ **COMPLETED**: User Profile Settings Page - Comprehensive sidebar-based settings with 5 modules

## Recent Changes
- 2025-11-21: **COMPLETED**: Removed Old Drag-and-Drop Builder Components
  - Completely deleted old app-builder component directory (client/src/components/app-builder)
  - Fixed all routing to use new step-based builder at /create
  - Updated My Apps page to navigate to /create instead of /create-app
  - Cleaned up redirect logic in create-app.tsx
  - Status: Only new step-based builder exists in codebase
- 2025-11-21: **COMPLETED**: Step-Based App Builder Implementation
  - Replaced drag-and-drop canvas with guided step-based flow
  - Implemented 6 steps: Tutorial, App Basics, Category, Form, Flow & Logic, Publish & Share
  - Added 6 business categories (Consumer/Business/Retail/Information/Financial/Media services)
  - Built functional form builder with live preview (text, textarea, select fields)
  - Removed ALL placeholder data from builder and preview
  - Applied exact brand colors throughout (#ADD8E6, #DEDEDE, #BEB2B2, #333333, black)
  - Used Poppins for headings, Roboto for all body/labels/inputs
  - Status: Clean, professional step-based builder matching user's mockup
- 2025-11-21: **COMPLETED**: Simplified Dashboard Design
  - Dashboard now shows ONLY 3 navigators: My App, Marketplace, Community + "Create new app" button
  - Removed complex sidebar - using clean horizontal navigation
  - App builder is standalone page without dashboard sidebar
  - Applied exact brand colors throughout
  - Applied Poppins font for headings, Roboto for body text globally
  - Status: Clean, minimal design matching user requirements
- 2025-11-21: **COMPLETED**: Business-Focused Platform Updates
  - Updated landing page to reflect business-oriented platform focus
  - Removed specific mentions of AI chatbots, image generators, analytics tools
  - Replaced with generic business features: No-Code Builder, AI Integration, Smart Automation
  - Added Enterprise Security and Team Collaboration features
  - Updated all sections to use exact brand color scheme
  - Applied blurred ellipse background effect to hero section
  - Status: Landing page now properly reflects business focus
- 2025-01-20: **COMPLETED**: Fixed Authentication System Issues
  - Resolved login failures for demo credentials (demo@yvie.ai / demo123)
  - Fixed session persistence and user data retrieval across server restarts
  - Demo user now persists in memory storage with proper initialization
  - Added special authentication handling for demo account
  - Authentication system fully operational and tested
- 2025-01-20: **COMPLETED**: Authentication System Database Storage Fix
  - Fixed user registration to properly save data to in-memory storage
  - Resolved authentication login issues with proper password comparison
  - Added comprehensive user CRUD operations in storage layer
  - Implemented settings API endpoints for profile management
  - Verified authentication flow: registration → login → session persistence working
- 2025-01-20: **COMPLETED**: Comprehensive User Profile Settings Page
  - Created full-featured settings page with professional sidebar layout
  - Implemented 5 main settings modules: Profile, Security, Notifications, Privacy, Appearance
  - Added form validation with Zod schemas and react-hook-form integration
  - Built responsive sidebar navigation with active state indicators
  - Implemented backend API endpoints for all settings operations
  - Professional dark theme design with proper spacing and typography
- 2025-01-07: **COMPLETED**: Full Authentication System Implementation
  - Replaced Replit Auth with email/password + Google OAuth system
  - Created comprehensive auth-page.tsx with unified login/signup forms
  - Implemented secure password hashing with scrypt
  - Added session management with express-session and memory store
  - Updated user schema to support both authentication methods
  - Tested and verified: registration, login, session persistence working

## User Preferences
- Uses exact brand colors: #ADD8E6 (Light Blue Primary), #DEDEDE (Light Gray Text), #BEB2B2 (Inactive Gray), #333333 (Dark Text), Black background
- Platform is business-focused, NOT specifically for AI chatbots/image generators/analytics
- Prefers clean, futuristic, minimal design aesthetic
- Features should be added incrementally based on user direction
- Typography: Poppins for headlines, Roboto for body text
- Dashboard: Only 3 navigators (My App, Marketplace, Community) + Create button - NO complex sidebar
- App Builder: Step-based guided flow (Tutorial → App Basics → Category → Form → Flow & Logic → Publish & Share)

## Project Architecture

### Frontend (React + TypeScript)
- Vite build system with hot reload
- Tailwind CSS with custom brand colors
- shadcn/ui component library
- TanStack Query for data fetching
- Wouter for routing

### Backend (Node.js + Express)
- PostgreSQL database with Drizzle ORM
- Email/Password + Google OAuth authentication
- RESTful API endpoints
- Session management with express-session

### Database Schema
- Users, Apps, Templates, Posts, Notifications, UserStats tables
- Proper relations and foreign keys
- Sample data for development

### Current App Builder Architecture
- **Page**: client/src/pages/app-builder.tsx - Step-based guided flow
- **Route**: /create - Main app builder entry point
- **Steps**: Tutorial, App Basics, Category, Form, Flow & Logic, Publish & Share
- **Categories**: 6 business categories (Consumer/Business/Retail/Information/Financial/Media services)
- **Form Builder**: Add/remove fields with labels and types (text, textarea, select)
- **Live Preview**: Real-time preview showing app name, description, category, and form fields
- **Design**: Exact brand colors, Poppins for headings, Roboto for body text

## Next Development Priorities
1. **Complete App Builder Functionality**
   - Implement Flow & Logic step with actual workflow controls
   - Implement Publish & Share step with deployment options
   - Add backend API for saving apps
   - Add app management (edit, delete, duplicate)

2. **Backend API Development**
   - Complete CRUD operations for apps
   - App deployment and hosting logic
   - Template management system
   - Community features (posts, comments, ratings)
   - Notification system

3. **Additional Features**
   - Component execution engine
   - Workflow processing pipeline
   - Error handling and logging
   - Analytics and monitoring

## Technical Decisions
- Using Drizzle ORM for type-safe database operations
- Implementing server-side validation with Zod schemas
- Storing app configurations as JSON in database
- Building modular step-based builder system for extensibility
- Step-based guided flow instead of drag-and-drop for better UX
