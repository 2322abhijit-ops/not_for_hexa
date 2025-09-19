# MediCode Pro - Medical Coding AI System

## Overview

MediCode Pro is an AI-powered medical coding system designed to extract and validate medical codes from claim documents. The application processes PDF and DOCX files to identify various types of medical codes (CPT, ICD-10-CM, HCPCS, etc.) using OpenAI's GPT-5 model, providing healthcare professionals with automated code extraction, review capabilities, and comprehensive analytics.

The system is built as a full-stack web application with a React frontend and Express.js backend, utilizing PostgreSQL for data persistence and Drizzle ORM for database operations.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript, using Vite for build tooling
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack Query (React Query) for server state management
- **UI Components**: Radix UI primitives with shadcn/ui component library
- **Styling**: Tailwind CSS with CSS variables for theming
- **Form Handling**: React Hook Form with Zod validation

### Backend Architecture
- **Runtime**: Node.js with TypeScript and ES modules
- **Framework**: Express.js for REST API endpoints
- **File Processing**: Multer for file uploads, PDF.js for PDF parsing
- **AI Integration**: OpenAI API (GPT-5) for medical code extraction and analysis
- **Database**: Drizzle ORM with PostgreSQL (Neon Database)
- **Development**: Development server with Vite integration for SSR capabilities

### Data Architecture
The system manages four core entities:
- **Users**: Basic user authentication and management
- **Claim Files**: Uploaded documents with processing status tracking
- **Medical Codes**: Extracted codes with confidence scores and validation status
- **Processing Stats**: Analytics data for system performance monitoring
- **Code Rates**: Pricing information for different medical codes

### Storage Strategy
- **Primary Storage**: In-memory storage with database fallback pattern
- **File Storage**: Local filesystem for uploaded documents
- **Session Management**: PostgreSQL session storage with connect-pg-simple

### Medical Code Processing Pipeline
1. **Document Upload**: PDF/DOCX files processed through dedicated parsers
2. **AI Extraction**: OpenAI GPT-5 analyzes document content to identify medical codes
3. **Code Classification**: Supports CPT, ICD-10-CM, HCPCS, CDT, NDC, MS-DRG, and APC codes
4. **Validation Workflow**: Multi-stage review process (extracted → verified → review_required → rejected)
5. **Rate Calculation**: Automated pricing based on standard medical billing rates

### User Interface Design
- **Dashboard**: Central hub showing processing statistics and recent activity
- **Upload Interface**: Drag-and-drop file upload with real-time processing status
- **Coding Review**: Comprehensive table view for code validation and editing
- **Analytics**: Visual charts and metrics for system performance analysis

## External Dependencies

### Database Services
- **Neon Database**: PostgreSQL hosting with serverless connection pooling
- **Drizzle Kit**: Database migrations and schema management

### AI Services
- **OpenAI API**: GPT-5 model for medical code extraction and sentiment analysis
- **PDF Processing**: PDF.js for server-side PDF text extraction

### UI Libraries
- **Radix UI**: Accessible component primitives for complex UI elements
- **Lucide Icons**: Consistent iconography throughout the application
- **Date-fns**: Date manipulation and formatting utilities

### Development Tools
- **Vite**: Fast development server with HMR and optimized production builds
- **TypeScript**: Type safety across frontend, backend, and shared schemas
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **ESBuild**: Fast JavaScript bundling for production server builds

### Authentication & Session Management
- **connect-pg-simple**: PostgreSQL-based session storage
- **Express Sessions**: Server-side session management

The application follows a monorepo structure with shared TypeScript schemas, enabling type safety across the full stack while maintaining clear separation between client and server concerns.