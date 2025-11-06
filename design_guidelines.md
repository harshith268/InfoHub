# InfoHub - Design Guidelines

## Design Approach

**Selected Approach:** Design System - Material Design inspired with modern utility aesthetics

**Rationale:** InfoHub is a utility-focused SPA demonstrating technical proficiency. The design should emphasize clarity, usability, and modern web standards while keeping the three modules visually distinct yet cohesive.

## Core Design Elements

### Typography

**Font Family:**
- Primary: Inter (Google Fonts) - clean, highly readable sans-serif
- Monospace: JetBrains Mono - for numerical displays (currency, temperature)

**Hierarchy:**
- Page Title: text-3xl, font-bold (App name "InfoHub")
- Module Headings: text-2xl, font-semibold
- Data Display (temperature/currency): text-4xl or text-5xl, font-bold with monospace
- Labels/Secondary: text-sm, font-medium
- Body/Description: text-base, font-normal

### Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, and 16
- Component padding: p-6 or p-8
- Section spacing: space-y-4 or space-y-6
- Button padding: px-6 py-3
- Card gap: gap-6

**Container Structure:**
- Max width: max-w-4xl mx-auto for main content
- Horizontal padding: px-4 md:px-6 for responsive spacing
- Full-height container: min-h-screen

### Component Library

#### Navigation (Tab System)
- Horizontal tab bar below app header
- Three equal-width tabs for Weather, Currency, Quote
- Active tab indicator: bottom border (border-b-2) or subtle background
- Transition on tab switch: smooth content fade
- Mobile: Full-width stacked tabs or horizontal scroll

#### Module Cards
- Elevated card design with rounded-xl borders
- Consistent padding (p-8)
- Shadow: shadow-lg for depth
- Each module occupies full content width within container
- Minimum height to prevent content jumping

#### Weather Module
- Large temperature display (centered)
- Icon or emoji representing weather condition
- Location name above temperature
- Condition description below
- Additional data (humidity, wind) in smaller text grid below main display

#### Currency Converter
- Single input field (labeled "Amount in INR")
- Input styling: border, rounded-lg, p-3
- Display conversion results in two distinct result cards
- Result cards: Side-by-side on desktop (grid-cols-2), stacked on mobile
- Each result shows: Currency code, converted amount in large text, exchange rate in small text

#### Quote Generator
- Quote text: Large, centered, with quotation marks
- Quote styling: Italic or distinct treatment
- Author attribution: Right-aligned, smaller text, with em-dash
- Refresh button below quote (if implementing refresh functionality)

#### Loading States
- Spinner or pulsing animation centered in module area
- "Loading..." text below spinner
- Consistent height during loading to prevent layout shift

#### Error States
- Alert-style box with distinct border
- Error icon (exclamation or X)
- Error message in readable text
- Retry button if applicable
- Maintain same height as loaded content

#### Buttons
- Primary CTA style: Solid background, rounded-lg, px-6 py-3
- Hover: Slight opacity change (hover:opacity-90)
- Active: Scale down slightly (active:scale-95)
- Tab buttons: Minimal style with active state distinction

### Responsive Behavior

**Breakpoints:**
- Mobile: Base (< 640px) - single column, stacked elements
- Tablet: md (≥ 768px) - wider cards, side-by-side currency results
- Desktop: lg (≥ 1024px) - optimal spacing and sizing

**Mobile Optimizations:**
- Larger touch targets (min-height: h-12 for buttons)
- Reduced padding where appropriate (p-4 instead of p-8)
- Stack currency conversion results
- Full-width tab buttons

### Visual Consistency

**Borders & Radius:**
- Cards: rounded-xl (border-radius: 0.75rem)
- Inputs: rounded-lg (border-radius: 0.5rem)
- Buttons: rounded-lg

**Shadows:**
- Cards: shadow-lg
- Active/focused inputs: ring-2 for focus states

**Spacing Rhythm:**
- Consistent vertical spacing between sections: space-y-6
- Internal component spacing: space-y-4

## Images

**No hero images required** - this is a utility application focused on functionality.

**Icon Integration:**
- Use Heroicons (via CDN) for UI icons (refresh, location pin, error indicators)
- Weather condition representations can use Unicode emoji or weather icon font
- Currency symbols using standard text or icons

## Implementation Notes

- Single-page layout with tab-based navigation (no routing required)
- All three modules follow identical structural patterns for consistency
- Maintain fixed container height during state transitions (loading ↔ loaded ↔ error)
- Use conditional rendering for active tab
- Animations: Keep minimal - simple fade transitions between tabs (transition-opacity duration-200)
- Focus on data clarity and readability over decorative elements
- Ensure all interactive elements have clear visual feedback