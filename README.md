# RiskLens - AI-Powered Construction Risk Review Platform

A production-quality MVP frontend for an AI-assisted Construction Risk Review Platform. This is a clickable demo that looks and feels like a real SaaS product ready for investment and client presentation.

## 🎯 Features

- **Landing Page**: Hero section, features, pricing, trust indicators, and footer
- **Authentication UI**: Clean login + signup toggle with form validation
- **User Dashboard**: Sidebar navigation, stats cards, recent uploads, quick actions
- **File Upload Portal**: Drag & drop upload, project form, progress animation, success state
- **Payment Page**: Stripe-style mock checkout with pricing tiers
- **Admin Dashboard**: Project table with status badges, pagination, and detail modal

## 🧱 Tech Stack

- Pure HTML5
- TailwindCSS (via CDN)
- Vanilla JavaScript (no dependencies)
- Google Fonts (Inter)
- Custom SVG icons

## 🚀 Quick Start

Simply open `index.html` in any modern browser:

```bash
# Option 1: Open directly
open index.html

# Option 2: Use a local server (recommended for full functionality)
python3 -m http.server 8080
# Then visit http://localhost:8080
```

## 📱 Pages Overview

### 1. Landing Page
- Hero section with animated stats preview
- Feature cards with hover effects
- Trust section with client logos
- Pricing section with toggle options
- CTA and footer sections

### 2. Authentication
- Toggle between Login and Sign Up tabs
- Form validation with error states
- "Remember me" checkbox
- Social branding on the left panel

### 3. User Dashboard
- Sidebar navigation with active state highlighting
- Stats cards with trend indicators
- Recent uploads list with status badges
- Quick action CTA banner
- Dashboard/Reports/Settings sections

### 4. File Upload Portal
- Project details form (name, location, type)
- Drag & drop zone with file type indicators
- File list with remove functionality
- Animated progress bar
- Success confirmation state

### 5. Payment Page
- Plan selection cards
- Stripe-style payment form
- Card icons and security badges
- Order summary with VAT calculation
- Pay button with loading state

### 6. Admin Dashboard
- Dark sidebar with admin branding
- Stats overview cards
- Searchable table with filters
- Status badges (Pending, In Review, Completed)
- Modal detail view
- Pagination controls

## 🎨 Design System

### Colors
- Primary: Blue (#3b82f6)
- Background: Slate (#f8fafc)
- Cards: White with subtle shadows
- Text: Slate variants

### Typography
- Font: Inter (Google Fonts)
- Headings: Bold/Semibold
- Body: Regular/Medium

### Components
- Rounded cards with subtle shadows
- Smooth hover transitions
- Status badges with semantic colors
- Toast notifications
- Modal dialogs with backdrop

## ⚙️ Interactions

- SPA-style page navigation (no page reload)
- Toast notifications on actions
- Drag & drop file upload
- Progress animation on submission
- Modal for project details
- Form validation feedback

## 📊 Mock Data

The application uses realistic dummy data including:
- User profiles (John Smith, etc.)
- Project names (Tower Bridge Renovation, etc.)
- File listings with sizes
- Status indicators (Processing/Completed/Pending)
- Payment amounts with VAT calculations

## 📱 Responsive Design

- Mobile-first approach
- Responsive sidebar (collapsible on mobile)
- Adaptive grid layouts
- Touch-friendly interactions
- Breakpoints for tablet and desktop

## 🔒 Security Notes

- This is a frontend demo only (no backend)
- No real authentication or payment processing
- All data is client-side and resets on refresh
- Form validation is for UI demonstration only