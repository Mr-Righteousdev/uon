# DESIGN BRIEF — University of Nairobi Website Redesign
> This file is a brief for the AI design agent using Impeccable + OpenCode.
> Read this fully before starting. Then run `/impeccable craft` to begin.

---

## PROJECT OVERVIEW

**Client:** University of Nairobi
**Current Website:** https://www.uonbi.ac.ke
**Location:** University Way, Nairobi, Kenya
**Type:** Public Research University — Kenya's oldest and largest
**Goal:** Redesign the university website to be clean, modern and easy to
navigate — so students, staff and visitors can find what they need fast,
without feeling lost in an overwhelming wall of content.

---

## WHO USES THIS WEBSITE

- **Prospective students** researching programmes and admission requirements
- **Current students** looking for the student portal, results and timetables
- **Academic staff** accessing faculty pages and research publications
- **Parents** checking fees, accommodation and campus life
- **Employers and partners** looking for research and collaboration opportunities
- Majority of users are on **Android phones** on campus or mobile data

---

## WHAT TO KEEP (Strengths — Do Not Remove These)

- University of Nairobi branding — navy blue, gold and white colour scheme
- Complete coverage of all faculties, schools and departments — keep this depth
- News and events section — students rely on this; keep it on the homepage
- Social media links — keep them in the footer and header
- Individual faculty and school pages — improve them, do not remove them

---

## WHAT TO FIX (Weaknesses — These Must Be Solved in the Redesign)

### Fix 1 — Cluttered, Overwhelming Homepage
The current homepage fires too many sections, banners and links at once.
**Solution:** Simplify the homepage to a clean, prioritised layout:
- One bold hero with a search bar and two paths: "I am a Student" / "I am a Visitor"
- Limit homepage sections to: Hero → Quick Links → News → Events → Footer
- Remove all redundant banners and rotating announcements

### Fix 2 — Outdated Visual Design
The site looks stuck in 2012 — old fonts, flat tables, zero visual hierarchy.
**Solution:** Apply a modern academic design language:
- Distinct typographic scale (large headings, clear subheadings, readable body)
- Clean card-based layouts for faculties, news and events
- Consistent icon set for department links

### Fix 3 — Broken and Dead Links
Several faculty and department pages return 404 errors.
**Solution:** Audit and rebuild all navigation links. Every menu item must
lead to a real, working page. Show a clean custom 404 page for anything
that cannot be restored yet.

### Fix 4 — Student Portal Is Buried
The student portal login is hidden in small text — students can't find it fast.
**Solution:** Place a clearly labelled "Student Portal" button in the top-right
of the header on every single page. It must never be more than one click away.

### Fix 5 — Broken Mobile Experience
On phones the text overlaps, menus don't collapse, and tables spill off-screen.
**Solution:** Full mobile-first rebuild. Navigation collapses to a hamburger menu.
All tables become stacked card layouts on mobile. Minimum 16px body text.

### Fix 6 — No Accessibility Features
Poor colour contrast, no font size controls, no screen-reader structure.
**Solution:**
- All text must meet WCAG AA colour contrast ratio
- Proper heading hierarchy (H1 → H2 → H3) throughout
- Alt text on all images
- Font minimum 16px body, scalable

---

## DESIGN DIRECTION

### Colours
- **Primary:** UoN Navy Blue — `#002147` (academic authority, trust)
- **Accent:** UoN Gold — `#C9A84C` (prestige, achievement)
- **Surface:** Pure White — `#FFFFFF`
- **Background:** Light Campus Grey — `#F4F5F7`
- **Text:** Deep Charcoal — `#1A1A1A`
- Do NOT use bright neon or playful colours — this is a serious institution

### Typography
- **Headings:** Libre Baskerville — classic academic serif, strong and readable
- **Body:** Lato — clean, modern, legible at all sizes
- Minimum body size: 16px on desktop, 15px on mobile
- Do NOT use Inter, Arial or generic system fonts

### Tone & Feel
- **Academic and authoritative** — Kenya's leading university must look the part
- **Clear and navigable** — students are often in a hurry; reduce friction everywhere
- **Welcoming to newcomers** — prospective students should feel inspired, not confused

### Layout
- Hero: Full-width with a campus aerial photo, bold university tagline,
  a smart search bar, and two CTA buttons: "Explore Programmes" and "Student Portal"
- Sections in order: Hero → Quick Access Links → Faculties → News → Events → Research Highlights → Footer
- Two-column grid for faculties on desktop, single column on mobile
- Clean, minimal footer with four columns: About | Academics | Students | Contact

---

## PAGES TO BUILD

1. **Homepage** — Hero, Quick Links, Faculty grid, News, Events, Footer
2. **Faculties & Schools Page** — Full grid of all schools with names, icons and links
3. **Programmes Page** — Searchable and filterable list of undergraduate and postgraduate programmes
4. **Student Portal Page** — Login form (clean, simple), links to common student tools
5. **News & Events Page** — Clean list of articles and upcoming events with dates
6. **Contact & Campus Map Page** — Campus map placeholder, key contacts by department

---

## AGENT COMMANDS TO RUN (in order)

```
/impeccable teach        ← Load this brief as design context
/impeccable craft        ← Build the full homepage first
/audit homepage          ← Check accessibility and performance
/critique homepage       ← Review UX hierarchy and flow
/polish homepage         ← Clean up before moving on
/adapt mobile            ← Ensure perfect phone experience
/harden contact-form     ← Solidify the enquiry and portal forms
/typeset                 ← Refine font and text hierarchy
/layout                  ← Fix spacing and visual rhythm
/polish all              ← Final pass across all pages
```

---

## ANTI-PATTERNS TO AVOID (Impeccable Rules)

- No Inter or Arial as primary typeface
- No rotating banners or auto-playing carousels
- No walls of text — every section must be scannable
- No gray text on navy or dark backgrounds
- No cards nested inside cards
- No more than 7 items in any navigation menu
- No blinking or flashing elements — this is an academic institution

---

## OUTPUT EXPECTED

A complete, multi-page HTML/CSS website that a developer can deploy.
Mobile-first, accessible, fast-loading. Must feel like a modern African
university competing on the world stage — not a site from 2009.
