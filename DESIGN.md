# Design System - University of Nairobi

## Colors
- **Primary:** Navy Blue `#002147` (academic authority, trust)
- **Accent:** Gold `#C9A84C` (prestige, achievement)
- **Surface:** White `#FFFFFF`
- **Background:** Light Campus Grey `#F4F5F7`
- **Text:** Deep Charcoal `#1A1A1A`
- **Secondary Text:** `#4A5568`
- **Border:** `#E2E8F0`

## Typography
- **Headings:** Libre Baskerville, serif (classic academic)
- **Body:** Lato, sans-serif (clean, modern, legible)
- **Scale:**
  - H1: 2.5rem (40px), weight 700
  - H2: 2rem (32px), weight 600
  - H3: 1.5rem (24px), weight 600
  - Body: 1rem (16px), weight 400
  - Small: 0.875rem (14px)
- **Line height:** 1.6 for body, 1.2 for headings

## Layout
- **Max content width:** 1200px
- **Spacing scale:** 4px base (0.25rem)
  - xs: 0.25rem, sm: 0.5rem, md: 1rem, lg: 1.5rem, xl: 2rem, 2xl: 3rem, 3xl: 4rem
- **Grid:** 12-column, 24px gutters
- **Responsive breakpoints:**
  - Mobile: < 640px
  - Tablet: 640px - 1024px
  - Desktop: > 1024px

## Components

### Header
- Fixed top, white background with subtle shadow
- Logo (left), navigation (center), Student Portal button (right)
- Mobile: hamburger menu

### Hero Section
- Full-width, subtle background pattern or gradient overlay
- Bold tagline, search bar, two CTA buttons

### Cards
- White background, subtle border, 8px border-radius
- Hover: slight elevation increase
- Used for faculties, news items, events

### Buttons
- **Primary:** Navy background, white text, gold hover
- **Secondary:** White background, navy border
- **Accent:** Gold background, navy text
- Height: 44px minimum, padding: 0 24px

### Footer
- Four columns: About, Academics, Students, Contact
- Navy background, white text
- Social links

## Pages to Build
1. Homepage (index.html)
2. Faculties & Schools (faculties.html)
3. Programmes (programmes.html)
4. Student Portal (portal.html)
5. News & Events (news.html)
6. Contact & Campus Map (contact.html)

## Anti-Patterns to Avoid
- No Inter or Arial as primary typeface
- No rotating banners or auto-playing carousels
- No walls of text
- No gray text on navy backgrounds
- No cards nested inside cards
- No more than 7 items in navigation menu
- No blinking or flashing elements