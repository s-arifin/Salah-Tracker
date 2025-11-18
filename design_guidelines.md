# Muslim Salah Tracker - Design Guidelines

## Design Approach

**Selected Approach:** Hybrid - Utility-focused with spiritual significance

**Reference Inspiration:** Linear (for clean utility), Apple Health/Fitness apps (for tracking patterns), Islamic app aesthetics (Quran.com, Muslim Pro)

**Core Principle:** Minimalist functionality meeting spiritual reverence - clean, distraction-free interface that respects the sacred nature of prayer while providing effortless tracking.

**Visual Direction:** The user has specified a modern dark black and green theme - this establishes the foundational aesthetic.

---

## Typography System

**Font Stack:**
- Primary: Inter (via Google Fonts CDN) - clean, highly legible for UI and data
- Accent: Amiri (via Google Fonts CDN) - Arabic-influenced serif for prayer names, adds cultural authenticity

**Hierarchy:**
- Prayer Times (Large Display): 3xl to 4xl, font-semibold
- Prayer Names (Fajr, Dhuhr, etc.): xl to 2xl, Amiri font
- Countdown/Status: lg to xl, font-medium
- Body/Labels: base to lg, font-normal
- Small Meta: sm, font-light

---

## Layout & Spacing System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, and 16
- Tight spacing: p-2, gap-2 (within cards)
- Standard spacing: p-4, p-6, gap-4 (component padding)
- Section spacing: p-8, py-12, gap-8 (major sections)
- Generous spacing: p-16 (page containers on desktop)

**Grid Structure:**
- Mobile: Single column, full-width cards
- Desktop: Max-width container (max-w-4xl centered), grid for prayer times when beneficial

**Vertical Rhythm:**
- Main sections: py-8 on mobile, py-12 on desktop
- Card spacing: mb-6 to mb-8 between major elements
- Consistent use of space-y-4 for stacked elements

---

## Core Component Library

### 1. Prayer Time Cards
- Large, prominent cards for each of 5 daily prayers
- Grid layout: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Each card contains:
  - Prayer name (Amiri font, prominent)
  - Prayer time (large, clear typography)
  - Completion checkbox/checkmark
  - Countdown if next upcoming prayer
- Rounded corners: rounded-xl
- Subtle borders and shadows for depth

### 2. Progress Dashboard
- Circular progress indicator showing daily completion (e.g., 3/5 prayers)
- Percentage display in center
- Positioned prominently at top of app
- Size: w-32 h-32 to w-40 h-40
- Stroke-based SVG circle for progress visualization

### 3. Next Prayer Countdown
- Sticky or prominent placement showing time until next prayer
- Format: "3h 24m until Asr"
- Icon: Clock or prayer symbol from Heroicons
- Padding: p-6, rounded-lg card

### 4. Calendar/History View
- Month grid showing prayer completion patterns
- Days with checkmarks for completed prayers
- Heat map style showing consistency
- Simple table or grid: grid-cols-7 for week days

### 5. Location Settings
- City selector dropdown or modal
- Current location display with edit capability
- Clean form inputs with labels
- Settings accessible via gear icon (Heroicons)

### 6. Navigation
- Bottom tab bar on mobile OR top header with navigation
- Icons for: Home (prayer times), History, Settings
- Active state indication
- Icon source: Heroicons (outline for inactive, solid for active)

---

## Interactive Elements

**Buttons:**
- Primary CTA: Large, rounded-lg, font-semibold
- Secondary: Outlined or ghost style
- Icon buttons: p-2 to p-3, rounded-full
- Button backgrounds on darker surfaces: Use subtle backdrop blur (backdrop-blur-sm)

**Form Inputs:**
- Consistent height: h-12
- Rounded: rounded-lg
- Padding: px-4
- Clear focus states (ring)

**Checkboxes/Prayer Completion:**
- Large touch targets: w-8 h-8 minimum
- Smooth check animation (simple transition)
- Visual feedback on completion

---

## Iconography

**Icon Library:** Heroicons (via CDN)
- Prayer/Mosque icon for app identity
- Clock for countdowns
- Check/Checkmark for completed prayers
- Calendar for history view
- Settings gear for configuration
- Location pin for city selection
- Consistent sizing: w-5 h-5 for inline, w-6 h-6 to w-8 h-8 for featured

---

## Animations

**Minimal, Purposeful Motion:**
- Prayer completion: Simple scale or fade-in checkmark (transition-all duration-300)
- Card hover: Subtle lift (translate-y-0.5)
- Progress circle: Smooth fill animation on load
- NO excessive parallax, scrolling effects, or distracting movements

---

## Special Considerations

**Islamic Design Respect:**
- Geometric patterns as subtle background elements (CSS-based, not image-heavy)
- Prayer names in Arabic script option with Amiri font
- Clean, distraction-free during prayer times
- Accessible qibla direction indicator if space permits

**Accessibility:**
- High contrast for text readability
- Clear focus states on all interactive elements
- Adequate touch targets (minimum 44x44px)
- ARIA labels for prayer completion status
- Keyboard navigation support

**Data Visualization:**
- Clean, minimalist charts for prayer history
- Use simple bar or dot indicators for completion patterns
- Avoid cluttered dashboards - focus on essential metrics

---

## Images

**No large hero image needed** - this is a utility app. Focus on functional interface.

**Optional Subtle Elements:**
- Small geometric Islamic pattern as background texture (CSS or SVG)
- Mosque silhouette icon for branding
- Keep imagery minimal and purposeful