# OneRoute — DESIGN.md

> **Product:** Scheduled, route-based goods mobility platform for Indian daily-trade markets (vegetables, dairy, mithai, dry goods) serving vendors between Alampur and Sector 24 market, NCR.
> **Design Direction:** Refined premium dark UI — cinematic, minimalist, mobile-first. Inspired by high-end mobile app case study aesthetics: sleek emerald accents, deep charcoal surfaces, soft glow depth, and generous white space.

---

## 1. Visual Theme & Atmosphere

| Attribute | Value |
|-----------|-------|
| **Mood** | Calm authority. Infrastructure-grade trust with the warmth of a market you grew up in. |
| **Density** | Low-to-medium. Every section breathes. Generous vertical rhythm. |
| **Personality** | Precise, grounded, modern. Not startup-hustle — steady-state infrastructure. |
| **Metaphor** | A pre-dawn route: dark, purposeful, efficient. The city asleep, but goods already moving. |
| **Reference Aesthetic** | Premium mobile app case studies: centered phone mockups, cinematic full-bleed section backgrounds, glow halos behind devices, soft gradient cards. |
| **Anti-pattern** | No brutalist all-caps slabs. No aggressive neon. No hard geometric blocks. No market-stall noise. |

### Atmosphere Notes for Designers

The OneRoute visual system lives in the space between **fintech precision** and **logistics warmth**. Deep charcoal (#0d0d0d) replaces pure black to avoid harshness. The accent is a refined **emerald-mint** — energetic but not aggressive — used sparingly as a signal color, never as a fill. Every card has a subtle inner glow. Every section transition uses a soft gradient veil. Photography (where used) is desaturated and high-contrast, with an emerald color-grade overlay at 10–15% opacity.

---

## 2. Color Palette & Roles

### Primary Surface Stack

| Token | Hex | Role |
|-------|-----|------|
| `--color-void` | `#0a0a0a` | Deepest background — hero, full-bleed sections |
| `--color-base` | `#0d0d0d` | Default page background |
| `--color-surface-1` | `#141414` | Primary cards, section panels |
| `--color-surface-2` | `#1a1a1a` | Secondary cards, nested panels |
| `--color-surface-3` | `#222222` | Tertiary — hover states, dividers |
| `--color-border` | `#2a2a2a` | Subtle card borders |
| `--color-border-glow` | `rgba(94,234,156,0.12)` | Hovered card border, active input |

### Accent — Emerald Mint

| Token | Hex | Role |
|-------|-----|------|
| `--color-accent` | `#5eea9c` | Primary CTA, active states, key data callouts |
| `--color-accent-bright` | `#7bf0b0` | Hover state on accent |
| `--color-accent-dim` | `#3dcc7e` | Pressed state, secondary labels |
| `--color-accent-glow` | `rgba(94,234,156,0.18)` | Drop shadow / glow halo behind phone mockups |
| `--color-accent-subtle` | `rgba(94,234,156,0.06)` | Section background tint, tag backgrounds |

> **Note on brand heritage:** OneRoute's original neon lime (`#9ef01a`) is preserved as `--color-accent-legacy` for use in brand mark contexts only. The working UI and case study use the refined `--color-accent` emerald palette.

### Typography Colors

| Token | Hex | Role |
|-------|-----|------|
| `--color-text-primary` | `#f0f0f0` | Headings, primary body |
| `--color-text-secondary` | `#a0a0a0` | Supporting body, metadata |
| `--color-text-muted` | `#606060` | Captions, labels, footnotes |
| `--color-text-inverse` | `#0d0d0d` | Text on accent-filled elements |
| `--color-text-accent` | `#5eea9c` | Inline accent text, stat callouts |

### Semantic / Data Colors

| Token | Hex | Role |
|-------|-----|------|
| `--color-success` | `#5eea9c` | Shared with accent — on-route, delivered |
| `--color-warning` | `#f5c542` | Delay flag, capacity threshold |
| `--color-error` | `#ef5b5b` | Route disruption, cancellation |
| `--color-info` | `#5b9def` | Informational chip, tier badge |

### Gradient Recipes

```css
/* Hero section veil */
--gradient-hero: linear-gradient(180deg, #0a0a0a 0%, #0d1a12 60%, #0a0a0a 100%);

/* Section divider — subtle green bleed */
--gradient-section-bleed: radial-gradient(ellipse 80% 40% at 50% 0%, rgba(94,234,156,0.08) 0%, transparent 70%);

/* Card surface depth */
--gradient-card: linear-gradient(145deg, #1a1a1a 0%, #141414 100%);

/* Phone mockup background */
--gradient-mockup-stage: radial-gradient(ellipse 100% 80% at 50% 60%, rgba(94,234,156,0.15) 0%, #0a0a0a 65%);

/* Stat callout card */
--gradient-stat: linear-gradient(135deg, rgba(94,234,156,0.12) 0%, rgba(94,234,156,0.04) 100%);
```

---

## 3. Typography Rules

### Font Stack

| Role | Family | Weights Used | Source |
|------|--------|-------------|--------|
| **Display** | `Inter` | 300 (Light) | Google Fonts / Local |
| **Heading** | `Inter` | 400 (Regular), 500 (Medium) | Google Fonts / Local |
| **Subheading** | `Inter` | 500 (Medium) | |
| **Body** | `Inter` | 400 (Regular) | |
| **Label / Tag** | `Inter` | 600 (SemiBold) | |
| **Mono / Data** | `JetBrains Mono` | 400, 500 | Numbers, route IDs, metrics |

> **Design principle:** OneRoute uses Inter exclusively — no condensed faces, no display slab. Weight and scale alone create hierarchy. The brutalist all-caps condensed look is explicitly retired. Letter-spacing is tight-to-normal (-0.02em to 0em) for headings, +0.06em for labels.

### Type Scale

| Level | Size | Line Height | Weight | Letter-Spacing | Usage |
|-------|------|-------------|--------|----------------|-------|
| `--type-display-xl` | 72px / 4.5rem | 1.05 | 300 | -0.03em | Hero headline |
| `--type-display-lg` | 56px / 3.5rem | 1.08 | 300 | -0.02em | Section hero headline |
| `--type-h1` | 44px / 2.75rem | 1.12 | 400 | -0.02em | Section title |
| `--type-h2` | 32px / 2rem | 1.2 | 400 | -0.01em | Subsection title |
| `--type-h3` | 24px / 1.5rem | 1.3 | 500 | 0em | Card title, pull quote |
| `--type-h4` | 18px / 1.125rem | 1.4 | 500 | 0.01em | Label heading |
| `--type-body-lg` | 18px / 1.125rem | 1.7 | 400 | 0em | Lead body text |
| `--type-body` | 16px / 1rem | 1.75 | 400 | 0em | Standard body |
| `--type-body-sm` | 14px / 0.875rem | 1.65 | 400 | 0.01em | Supporting copy |
| `--type-caption` | 12px / 0.75rem | 1.5 | 400 | 0.04em | Captions, footnotes |
| `--type-label` | 11px / 0.6875rem | 1.4 | 600 | 0.08em | Tags, overlines, chip labels |
| `--type-mono` | 14px / 0.875rem | 1.6 | 400 | 0em | Route IDs, data values |

### Typographic Rhythm Rules

- **Overline:** All caps, `--type-label`, `--color-accent`, spaced 0.1em, used above every section headline to announce category ("RESEARCH FINDINGS", "DESIGN SYSTEM", "OUTCOMES")
- **Display headlines:** Light weight (300), never bold. Length capped at 10 words. Natural case — not all-caps.
- **Body paragraphs:** Max width 680px. Never full-width. Generous line-height (1.7–1.75).
- **Pull quotes:** `--type-h3`, weight 400, italic, left-bordered with `--color-accent`, 4px border.

---

## 4. Component Stylings

### 4.1 Buttons

#### Primary CTA
```css
.btn-primary {
  background: var(--color-accent);
  color: var(--color-text-inverse);
  font: 600 14px/1 'Inter', sans-serif;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  padding: 14px 28px;
  border-radius: 8px;
  border: none;
  transition: all 0.2s ease;
}
.btn-primary:hover {
  background: var(--color-accent-bright);
  box-shadow: 0 0 24px rgba(94,234,156,0.35);
  transform: translateY(-1px);
}
```

#### Secondary (Ghost)
```css
.btn-secondary {
  background: transparent;
  color: var(--color-text-primary);
  border: 1px solid var(--color-border);
  font: 500 14px/1 'Inter', sans-serif;
  letter-spacing: 0.04em;
  padding: 13px 27px;
  border-radius: 8px;
  transition: all 0.2s ease;
}
.btn-secondary:hover {
  border-color: var(--color-accent);
  color: var(--color-accent);
}
```

### 4.2 Cards

#### Standard Content Card
```css
.card {
  background: var(--gradient-card);
  border: 1px solid var(--color-border);
  border-radius: 16px;
  padding: 28px 32px;
  transition: border-color 0.25s ease, box-shadow 0.25s ease;
}
.card:hover {
  border-color: var(--color-border-glow);
  box-shadow: 0 8px 48px rgba(0,0,0,0.4), 0 0 0 1px rgba(94,234,156,0.08);
}
```

#### Stat Callout Card
```css
.card-stat {
  background: var(--gradient-stat);
  border: 1px solid rgba(94,234,156,0.15);
  border-radius: 12px;
  padding: 24px 28px;
}
.card-stat .stat-value {
  font: 300 48px/1 'Inter', sans-serif;
  color: var(--color-accent);
  letter-spacing: -0.03em;
}
.card-stat .stat-label {
  font: 400 13px/1.5 'Inter', sans-serif;
  color: var(--color-text-secondary);
  letter-spacing: 0.06em;
  text-transform: uppercase;
  margin-top: 8px;
}
```

#### Insight / Quote Card
```css
.card-insight {
  background: var(--color-surface-1);
  border-left: 3px solid var(--color-accent);
  border-radius: 0 12px 12px 0;
  padding: 20px 24px;
}
.card-insight .insight-text {
  font: 400 16px/1.7 'Inter', sans-serif;
  color: var(--color-text-primary);
  font-style: italic;
}
.card-insight .insight-attribution {
  font: 600 11px/1 'Inter', sans-serif;
  color: var(--color-accent);
  letter-spacing: 0.08em;
  text-transform: uppercase;
  margin-top: 12px;
}
```

### 4.3 Tags / Chips

```css
.tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: var(--color-accent-subtle);
  color: var(--color-accent);
  border: 1px solid rgba(94,234,156,0.18);
  border-radius: 100px;
  font: 600 11px/1 'Inter', sans-serif;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 6px 12px;
}
```

### 4.4 Phone Mockup Stage

```css
/* The cinematic centered phone presentation */
.mockup-stage {
  background: var(--gradient-mockup-stage);
  border-radius: 32px;
  padding: 80px 0;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
}
.mockup-stage::before {
  /* Ambient glow disc behind phone */
  content: '';
  position: absolute;
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, rgba(94,234,156,0.22) 0%, transparent 65%);
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  pointer-events: none;
}
.phone-frame {
  width: 280px;
  border-radius: 40px;
  box-shadow:
    0 0 0 1px rgba(255,255,255,0.08),
    0 24px 80px rgba(0,0,0,0.7),
    0 0 60px rgba(94,234,156,0.12);
  position: relative;
  z-index: 1;
}
```

### 4.5 Section Overline

```css
.section-overline {
  font: 600 11px/1 'Inter', sans-serif;
  color: var(--color-accent);
  letter-spacing: 0.12em;
  text-transform: uppercase;
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}
.section-overline::before {
  content: '';
  display: block;
  width: 24px;
  height: 1px;
  background: var(--color-accent);
}
```

### 4.6 Navigation

```css
.nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: rgba(13,13,13,0.85);
  backdrop-filter: blur(20px) saturate(180%);
  -webkit-backdrop-filter: blur(20px) saturate(180%);
  border-bottom: 1px solid var(--color-border);
  z-index: 100;
  padding: 0 48px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.nav-logo {
  font: 600 18px/1 'Inter', sans-serif;
  color: var(--color-text-primary);
  letter-spacing: -0.02em;
}
.nav-logo span { color: var(--color-accent); }
.nav-links a {
  font: 400 14px/1 'Inter', sans-serif;
  color: var(--color-text-secondary);
  text-decoration: none;
  margin-left: 32px;
  transition: color 0.15s;
}
.nav-links a:hover { color: var(--color-text-primary); }
```

### 4.7 Subscription Tier Card

```css
/* Starter / Pro / Enterprise pricing cards */
.tier-card {
  background: var(--gradient-card);
  border: 1px solid var(--color-border);
  border-radius: 20px;
  padding: 40px 32px;
  position: relative;
  transition: all 0.3s ease;
}
.tier-card.featured {
  border-color: rgba(94,234,156,0.3);
  box-shadow: 0 0 0 1px rgba(94,234,156,0.1), 0 24px 64px rgba(0,0,0,0.5);
}
.tier-card.featured::before {
  content: 'MOST POPULAR';
  position: absolute;
  top: -1px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--color-accent);
  color: var(--color-text-inverse);
  font: 700 10px/1 'Inter', sans-serif;
  letter-spacing: 0.12em;
  padding: 6px 16px;
  border-radius: 0 0 8px 8px;
}
.tier-name {
  font: 500 14px/1 'Inter', sans-serif;
  color: var(--color-text-secondary);
  letter-spacing: 0.08em;
  text-transform: uppercase;
}
.tier-price {
  font: 300 48px/1 'Inter', sans-serif;
  color: var(--color-text-primary);
  letter-spacing: -0.03em;
  margin: 16px 0 4px;
}
.tier-price sub {
  font-size: 18px;
  font-weight: 400;
  color: var(--color-text-secondary);
  vertical-align: baseline;
  letter-spacing: 0;
}
.tier-capacity {
  font: 400 13px/1.5 'Inter', sans-serif;
  color: var(--color-accent);
}
```

### 4.8 Data Visualization — Route Map Overlay

```css
/* Inline route schematic / map card */
.route-map-card {
  background: var(--color-surface-1);
  border: 1px solid var(--color-border);
  border-radius: 20px;
  overflow: hidden;
  position: relative;
}
.route-map-card .map-overlay {
  /* SVG route lines: accent colored, dashed with dasharray animation */
  stroke: var(--color-accent);
  stroke-width: 2;
  stroke-dasharray: 6 4;
  opacity: 0.8;
}
.route-node {
  fill: var(--color-void);
  stroke: var(--color-accent);
  stroke-width: 2;
  r: 6;
}
.route-node.active {
  fill: var(--color-accent);
  filter: drop-shadow(0 0 8px rgba(94,234,156,0.5));
}
```

---

## 5. Layout Principles

### Grid System

| Context | Columns | Gutter | Max Width |
|---------|---------|--------|-----------|
| Desktop | 12 cols | 24px | 1280px |
| Tablet | 8 cols | 20px | 768px |
| Mobile | 4 cols | 16px | 390px |

### Spacing Scale (8px base)

| Token | Value | Use |
|-------|-------|-----|
| `--space-1` | 4px | Icon gap, inline fine-tune |
| `--space-2` | 8px | Tight internal padding |
| `--space-3` | 12px | Tag padding, list gap |
| `--space-4` | 16px | Card internal gap |
| `--space-5` | 24px | Card padding, section element gap |
| `--space-6` | 32px | Large card padding |
| `--space-7` | 48px | Section horizontal padding |
| `--space-8` | 64px | Section vertical gap |
| `--space-9` | 96px | Large section break |
| `--space-10` | 128px | Hero section top/bottom |
| `--space-11` | 160px | Full-bleed hero height complement |

### Layout Philosophy

- **Full-bleed sections** alternate between `--color-void` (#0a0a0a) and `--color-base` (#0d0d0d) to create visual rhythm without hard borders.
- **Centered content wells** max-width 1120px on desktop, horizontally padded at 48px desktop / 24px mobile.
- **Phone mockup stages** are full-width panels with the `--gradient-mockup-stage` background, containing a centered 280px-wide phone frame with glow.
- **Two-column layouts** use a 60/40 split (content/visual) not 50/50 — weighted toward context.
- **Stat grids** use a 4-column layout on desktop, 2-column on tablet, 1-column on mobile.
- **Breathing rule:** Minimum 96px (--space-9) vertical padding on every section. Never crowd.

---

## 6. Depth & Elevation

### Shadow System

| Level | CSS Value | Usage |
|-------|-----------|-------|
| `--shadow-sm` | `0 1px 3px rgba(0,0,0,0.4)` | Inline chip, small element |
| `--shadow-md` | `0 4px 16px rgba(0,0,0,0.5)` | Raised card |
| `--shadow-lg` | `0 12px 40px rgba(0,0,0,0.6)` | Modal, prominent card |
| `--shadow-xl` | `0 24px 80px rgba(0,0,0,0.7)` | Phone mockup |
| `--shadow-glow-sm` | `0 0 20px rgba(94,234,156,0.15)` | Accent element hover |
| `--shadow-glow-md` | `0 0 40px rgba(94,234,156,0.2)` | Active CTA button |
| `--shadow-glow-lg` | `0 0 80px rgba(94,234,156,0.18)` | Phone mockup ambient halo |

### Border Radius System

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 6px | Tags, chips, small inputs |
| `--radius-md` | 12px | Stat cards, small content cards |
| `--radius-lg` | 16px | Standard content cards |
| `--radius-xl` | 20px | Tier pricing cards, section panels |
| `--radius-2xl` | 24px | Large feature cards |
| `--radius-phone` | 40px | Phone mockup frame |
| `--radius-full` | 9999px | Pills, avatar rings |

### Surface Hierarchy

```
void (#0a0a0a)          ← Hero, full-bleed backgrounds
  └── base (#0d0d0d)    ← Page background
        └── surface-1 (#141414)  ← Primary cards
              └── surface-2 (#1a1a1a)  ← Nested cards
                    └── surface-3 (#222222)  ← Hover state overlay
```

---

## 7. Do's and Don'ts

### ✅ Do

- Use Inter Light (300) for all display headlines — elegance through restraint.
- Apply the section overline pattern (accent-colored all-caps label + 24px line) before every major heading.
- Let the emerald accent glow do the work: use it sparingly, and it sings. One accent element per visual unit.
- Give phone mockups their full ambient glow stage: the gradient background + radial halo is non-negotiable.
- Write numbers in JetBrains Mono — route counts, capacity figures, delivery times.
- Use italic body text for vendor quotes and field observation notes — it differentiates ethnographic data.
- Maintain 96px+ vertical padding between all sections. White (or rather: dark) space is the luxury here.
- Apply `backdrop-filter: blur(20px)` to any floating or sticky element (nav, modal) over dark backgrounds.
- Use the 60/40 column split for content-beside-visual layouts.

### ❌ Don't

- Don't use condensed or ultra-bold fonts for section titles. This is not a poster campaign.
- Don't fill entire card backgrounds with accent green — it reads as aggressive. Use it at 6–12% opacity.
- Don't use pure black (#000000) as a background. Use `--color-void` (#0a0a0a) or `--color-base` (#0d0d0d).
- Don't stack more than 3 cards horizontally on desktop without a visual break.
- Don't mix the emerald accent with warm yellow/orange — keep the palette cool and restrained.
- Don't use drop shadows that are colored anything other than transparent black or the emerald glow variants.
- Don't center-align body text. Only headlines and stat values center; body is always left-aligned.
- Don't use border-radius less than 6px on any interactive element.
- Don't write route data in a proportional font — always JetBrains Mono for data fields.

---

## 8. Responsive Behavior

### Breakpoints

| Name | Min-Width | Description |
|------|-----------|-------------|
| `xs` | 0px | Mobile portrait |
| `sm` | 480px | Mobile landscape / small tablet |
| `md` | 768px | Tablet |
| `lg` | 1024px | Desktop |
| `xl` | 1280px | Wide desktop |
| `2xl` | 1440px | Full HD |

### Responsive Rules

| Component | Mobile | Tablet | Desktop |
|-----------|--------|--------|---------|
| Nav | Hamburger, slide-in drawer | Same | Full horizontal link bar |
| Hero headline | `--type-h1` (44px) | `--type-display-lg` (56px) | `--type-display-xl` (72px) |
| Stat grid | 1 col | 2 col | 4 col |
| Phone mockup | Full width, single | Side by side (2 phones) | 3 phones or 1 prominent + UI detail |
| Tier cards | Stack vertical | 2 per row | 3 per row side by side |
| Two-column sections | Stack: visual above, text below | 50/50 | 60/40 |
| Card padding | 20px | 24px | 28–32px |
| Section padding | 64px 16px | 80px 24px | 96px 48px |

### Touch Targets

- Minimum tap target: 44×44px
- CTA buttons: minimum 48px height
- Navigation links: 48px height hit area
- Card tap area: entire card surface (cursor: pointer)

---

## 9. Agent Prompt Guide

### Quick Color Reference

```
Void background:    #0a0a0a
Base background:    #0d0d0d
Surface card:       #141414
Border default:     #2a2a2a
Accent emerald:     #5eea9c
Accent glow:        rgba(94,234,156,0.18)
Text primary:       #f0f0f0
Text secondary:     #a0a0a0
Text muted:         #606060
```

### Ready-to-Use Prompts

**Hero Section:**
```
Build a full-viewport hero section on a #0a0a0a background. Center an overline ("LOGISTICS INFRASTRUCTURE", emerald green, all-caps, 11px, +0.12em spacing, with a 24px horizontal rule before it), followed by a 72px light-weight Inter headline ("Moving goods before the city wakes."), a 18px secondary line in #a0a0a0, and two buttons (primary emerald + ghost). Apply a radial emerald glow at 8% opacity in the upper-center of the hero.
```

**Phone Mockup Stage:**
```
Create a full-width section with a radial gradient background (emerald glow at 15% center, fading to #0a0a0a). Center a 280px-wide phone frame (border-radius 40px) with a 1px rgba(255,255,255,0.08) border, a 80px/0.7 black drop shadow, and a 60px rgba(94,234,156,0.12) emerald ambient shadow. Place the UI screenshot inside. Add a subtle vignette overlay.
```

**Stat Card Grid:**
```
Create a 4-column grid of stat cards. Each card: #141414–#1a1a1a linear gradient background, 1px rgba(94,234,156,0.15) border, 12px radius, 24px padding. Stat value: 48px Inter Light, emerald #5eea9c. Label: 13px Inter Regular, #a0a0a0, uppercase, +0.06em spacing.
```

**Subscription Tier Cards:**
```
Three side-by-side pricing cards on #0d0d0d. Outer cards: standard dark card style. Middle card: 1px rgba(94,234,156,0.3) border + soft 24px emerald box-shadow + "MOST POPULAR" tag in emerald on dark, border-radius 20px. Tier name uppercase small, price in Inter Light 48px, per-month label in #a0a0a0, feature list with emerald checkmarks.
```

**Section with Overline:**
```
Section on #0d0d0d, 96px vertical padding, max-width 1120px centered. Start with an overline: emerald horizontal line (24px) + "USER RESEARCH" in emerald, 11px, uppercase, +0.12em. Followed by a 44px Inter Regular headline in #f0f0f0. Then 18px lead body in #a0a0a0, max-width 640px, line-height 1.7.
```

---

## 10. OneRoute Brand Specifics

### Voice & Tone (for copy within UI)

- **Grounded, not corporate.** We serve sabziwallas, dairy suppliers, mithai shops — real people with real schedules.
- **Precise, not jargon-heavy.** "Your slot: 5:20 AM, Bay 3" not "Logistical allocation pending confirmation."
- **Reassuring, not urgent.** "Your goods are on route." Not "TRACK NOW — TIME SENSITIVE."
- **Economical.** Every string under 8 words if possible. Data over prose in the product; prose over data in the case study.

### Product Vocabulary

| Raw Term | Display Term |
|----------|-------------|
| Vehicle | EV Unit |
| Slot | Capacity Slot |
| Driver | Route Partner |
| Pickup Point | Collection Node |
| Drop Point | Delivery Node |
| Route | Corridor |
| Tier | Plan |

### Route Corridor Reference (Alampur → Sector 24)

The primary corridor serves:
- **Origin hub:** Alampur wholesale mandi
- **Waypoints:** Sector 7 (dairy cluster), Sector 15 (mithai district), Sector 20 (dry goods market)
- **Terminus:** Sector 24 retail market
- **Operating window:** 04:00–08:00 AM daily (pre-market delivery)
- **Fleet:** Shared EV units (capacity 400–1200 kg per unit depending on tier)

### Subscription Tiers (Design Token Labels)

| Tier | Capacity | Token Name |
|------|----------|------------|
| Starter | 400 kg/day | `tier-starter` |
| Pro | 800 kg/day | `tier-pro` |
| Enterprise | 1200 kg/day | `tier-enterprise` |

### Cultural Design Notes

The design system acknowledges OneRoute's anthropological grounding:
- **Pre-dawn palette:** The dark surfaces reference the actual hour of operations — 4–8 AM before sunrise. This is not aesthetic darkness; it is contextual darkness.
- **Emerald accent:** References the green of fresh produce — vegetables, leafy sabzi — the primary cargo category.
- **Warm undertone in surface colors:** `#141414` has a fractional warm tint (R slightly > B) to avoid clinical coldness.
- **JetBrains Mono for data:** Route times, weights, slot IDs — the operational heartbeat — deserve a typeface that feels like a ledger, not a deck.
