# Overview

This is a multilingual website for Francesca Zannier's "Clown Through Mask" (CTM) workshops and methodology. The site presents information about the CTM approach - an experiential journey combining physical practice, improvisation, and mask work based on Richard Pochinko's teachings transmitted through Sue Morrison. The website serves both artists seeking professional development and individuals looking for transformative personal experiences through embodied exploration.

Built with Next.js 14, the application features a clean, warm design using a custom color palette (earth red, cream, deep blue) that reflects the authentic, depth-oriented nature of the work. The site is fully internationalized supporting Spanish (default), Italian, English, German, and Catalan.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

**Framework**: Next.js 14 with App Router and React Server Components
- Uses file-based routing with dynamic `[locale]` segments for internationalization
- Server-side rendering for optimal performance and SEO
- TypeScript for type safety across the application

**UI Component System**: Radix UI primitives with shadcn/ui styling patterns
- Headless, accessible components from Radix UI (@radix-ui/react-*)
- Custom styled with Tailwind CSS using the "new-york" style preset
- Class variance authority (CVA) for component variants
- Consistent design tokens defined in CSS custom properties

**Styling**: Tailwind CSS with custom configuration
- OKLCH color space for perceptually uniform colors
- Custom brand colors: earth red (primary), cream (background), deep blue (secondary)
- Responsive design with mobile-first approach
- Dark mode support through next-themes

**Internationalization (i18n)**:
- Middleware-based locale detection and routing
- Five supported locales: es (Spanish - default), it (Italian), en (English), de (German), ca (Catalan)
- Translation dictionary pattern in `lib/translations.ts`
- URL structure: `/{locale}/path` with automatic redirect from root to `/es`

## Data Flow & State Management

**Translation System**:
- Centralized translation keys in `lib/translations.ts`
- Type-safe `t()` function for retrieving translations by key and locale
- Translations organized by feature/component area

**Client-Side State**:
- React hooks (useState) for form interactions and UI state
- No global state management library (keeping it simple)
- Form data handled locally in page components

**Image Handling**:
- Next.js Image component for optimization
- Images referenced from `/images/` directory
- Responsive images with proper aspect ratios

## Routing & Navigation

**Page Structure**:
- Root layout (`app/layout.tsx`) - metadata and font configuration
- Locale layout (`app/[locale]/layout.tsx`) - shared header/footer
- Individual page routes under `app/[locale]/`
- Root page redirects to default locale

**Key Routes**:
- `/[locale]` - Homepage with hero, CTM overview, masks preview
- `/[locale]/que-es-ctm` - What is CTM (methodology explanation)
- `/[locale]/mascaras` - The 6 masks journey (12-day program)
- `/[locale]/para-quien` - Who it's for (target audiences)
- `/[locale]/bio` - About Francesca Zannier
- `/[locale]/talleres` - Workshops (different formats)
- `/[locale]/calendario` - Calendar/schedule
- `/[locale]/contacto` - Contact form
- `/[locale]/newsletter` - Newsletter signup

**Navigation Components**:
- Sticky header with desktop/mobile responsive menu
- Language switcher dropdown
- Footer with links and legal section

## Component Architecture

**Shared Components** (`components/`):
- `header.tsx` - Main navigation with locale switcher
- `footer.tsx` - Site footer with navigation links
- `language-switcher.tsx` - Dropdown for locale selection
- `newsletter-form.tsx` - Email signup form
- `theme-provider.tsx` - Dark mode provider wrapper

**UI Components** (`components/ui/`):
- Atomic design pattern with base components
- Button, Card, Input, Textarea, Dropdown Menu
- Radix primitives wrapped with consistent styling

**Layout Pattern**:
- Hero sections with full-width backgrounds
- Container-constrained content areas
- Grid-based layouts for content sections
- Card-based information presentation

## Form Handling

Currently uses client-side form state with console logging placeholders. Forms include:
- Contact form (name, email, message)
- Newsletter signup (email only)
- No backend integration yet - ready for API route implementation

## Build Configuration

**TypeScript**: Strict mode enabled
- Path aliases configured (`@/*` maps to root)
- ES6 target with Next.js plugin

**Styling Configuration**:
- Tailwind with CSS variables for theming
- Custom variant for dark mode
- Geist Sans and Geist Mono fonts

**Deployment**:
- Configured for Vercel deployment
- Vercel Analytics integrated
- Auto-synced from v0.app platform

# External Dependencies

## UI & Design Libraries

- **@radix-ui/react-\***: Headless UI component primitives (accordion, dialog, dropdown, popover, etc.)
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Type-safe component variants
- **tailwind-merge & clsx**: Class name utilities
- **lucide-react**: Icon library
- **next-themes**: Dark mode theming
- **geist**: Vercel's Geist font family

## Form & Validation

- **react-hook-form**: Form state management
- **@hookform/resolvers**: Form validation resolvers

## Data Visualization (installed but not actively used)

- **recharts**: Chart library
- **date-fns**: Date manipulation

## Carousel & UI Interactions

- **embla-carousel-react**: Carousel functionality
- **sonner**: Toast notifications
- **react-resizable-panels**: Resizable panel layouts

## Development & Deployment

- **Next.js 14**: React framework
- **Vercel Analytics**: Performance monitoring
- **TypeScript**: Type checking
- **autoprefixer**: CSS vendor prefixing

## Third-Party Integrations

**Current**: 
- Vercel (hosting and deployment)
- v0.app (design sync)

**Planned/Placeholder**:
- Newsletter provider (forms ready, integration pending)
- Contact form backend (structure in place)
- Potential calendar/booking system for workshops