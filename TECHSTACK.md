# PathFinder AI - Tech Stack

## Overview
PathFinder AI is a modern web application built with Next.js and powered by AI capabilities for career guidance and interview preparation.

## Core Technologies

### Frontend Framework
- **Next.js 15.3.3** - React framework with App Router, server components, and full-stack capabilities
- **React 18.3.1** - UI library for building component-based interfaces
- **React DOM 18.3.1** - React rendering for web applications
- **TypeScript 5.x** - Type-safe JavaScript with static typing

### Styling & UI
- **Tailwind CSS 3.4.1** - Utility-first CSS framework
- **PostCSS 8.x** - CSS transformation tool
- **Tailwind Animate** - Animation utilities for Tailwind
- **shadcn/ui Components** - Radix UI-based component library including:
  - Accordion, Alert Dialog, Avatar, Checkbox, Collapsible
  - Dialog, Dropdown Menu, Label, Menubar, Popover
  - Progress, Radio Group, Scroll Area, Select, Separator
  - Slider, Switch, Tabs, Toast, Tooltip
- **Lucide React** - Icon library (v0.475.0)
- **Class Variance Authority** - Utility for managing component variants
- **clsx** - Utility for constructing className strings
- **Tailwind Merge** - Merge Tailwind classes without conflicts

### AI & Machine Learning
- **Genkit 1.20.0** - Firebase's AI application framework
- **@genkit-ai/google-genai** - Google AI integration for Genkit
- **@genkit-ai/next** - Next.js integration for Genkit
- **Google Gemini** - AI model (configured as `googleai/gemini-2.5-flash`) for content generation

### Backend & Database
- **Firebase 11.9.1** - Backend-as-a-Service platform including:
  - Firebase Authentication
  - Cloud Firestore (NoSQL database)
  - Firebase App Hosting
- **Firestore Security Rules** - Database access control and validation

### Form Handling & Validation
- **React Hook Form 7.54.2** - Performant form library
- **@hookform/resolvers 4.1.3** - Validation resolvers for React Hook Form
- **Zod 3.24.2** - TypeScript-first schema validation

### Additional Libraries
- **date-fns 3.6.0** - Modern date utility library
- **react-day-picker 8.10.1** - Date picker component
- **react-dropzone 14.2.3** - File upload with drag-and-drop
- **embla-carousel-react 8.6.0** - Carousel component
- **recharts 2.12.7** - Charting library for data visualization
- **dotenv 16.5.0** - Environment variable management
- **wav 1.0.2** - WAV file processing
- **patch-package 8.0.0** - Package patching utility

## Development Tools

### Build & Development
- **Turbopack** - Next.js's fast bundler (via `--turbopack` flag)
- **Node.js 20.x** - JavaScript runtime
- **npm** - Package manager

### Code Quality
- **ESLint** - JavaScript/TypeScript linting (via Next.js)
- **TypeScript Compiler** - Type checking with `tsc --noEmit`

### Development Scripts
```json
{
  "dev": "next dev --turbopack -p 9002",
  "genkit:dev": "genkit start -- tsx src/ai/dev.ts",
  "genkit:watch": "genkit start -- tsx --watch src/ai/dev.ts",
  "build": "NODE_ENV=production next build",
  "start": "next start",
  "lint": "next lint",
  "typecheck": "tsc --noEmit"
}
```

## Architecture & Features

### AI Flows
The application includes several AI-powered flows:
- Career path recommendations
- Job trends analysis
- Resume analysis
- YouTube channel recommendations for learning
- Interview answer analysis
- Mock interview simulation
- AI mentor guidance

### Authentication & Security
- Firebase Authentication integration
- User profile management
- OAuth provider support
- Firestore security rules for data protection
- User-ownership model for data access

### Deployment
- **Firebase App Hosting** - Cloud hosting platform
- **apphosting.yaml** - Deployment configuration
- Auto-scaling configured with a maximum of 1 instance

## Project Structure
```
/
├── src/
│   ├── app/              # Next.js App Router pages
│   ├── ai/               # AI flows and Genkit configuration
│   ├── components/       # React components
│   │   ├── ui/          # shadcn/ui components
│   │   └── dashboard/   # Dashboard-specific components
│   ├── lib/             # Utility functions and helpers
│   └── hooks/           # Custom React hooks
├── docs/                # Documentation
├── firestore.rules      # Firestore security rules
├── apphosting.yaml      # Firebase App Hosting config
├── next.config.ts       # Next.js configuration
├── tailwind.config.ts   # Tailwind CSS configuration
├── tsconfig.json        # TypeScript configuration
└── components.json      # shadcn/ui configuration
```

## Key Integrations
1. **Google AI (Gemini)** - Powers AI-driven career guidance and interview features
2. **Firebase** - Handles authentication, database, and hosting
3. **shadcn/ui** - Provides accessible, customizable UI components
4. **Genkit** - Orchestrates AI workflows and integrations

## Development Environment
- **Port**: 9002 (development server)
- **Target**: ES2017
- **Module System**: ESNext with bundler resolution
- **Path Aliases**: `@/*` maps to `./src/*`
