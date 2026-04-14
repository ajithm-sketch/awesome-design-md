# OneRoute — UX/UI Case Study Design System
## Redesigned in the Athlevo Aesthetic: Sleek, Premium, Cinematic

> **Design Brief for Figma Execution**
> This document defines the complete visual language, typographic system, component library, and slide-by-slide layout specification for the OneRoute pitch deck / UX case study redesign. Hand this file to your Figma designer alongside the slide breakdown in `SLIDES.md`.

---

## 1. Visual Theme & Atmosphere

| Property | Value |
|---|---|
| **Design mood** | Cinematic, premium, refined — not brutalist, not aggressive |
| **Visual density** | Low density, generous breathing room, single-focus sections |
| **Primary texture** | Deep charcoal surfaces with soft luminous glow accents |
| **Motion language** | Subtle parallax implied; sections feel like long-scroll web reveal |
| **Photography role** | Documentary/ethnographic imagery treated as full-bleed with color-grade overlay |
| **Illustration role** | None. Data visualisations and UI mockups only |
| **Overall feel** | A Bloomberg Businessweek cover meets a Linear.app case study |

### Atmosphere Notes
- Every slide should feel like it was designed *after* an 8-hour Figma deep-work session, not assembled in PowerPoint
- Silence is a design element — use negative space as intentionally as you use content
- The product is logistics infrastructure for Indian markets; the case study aesthetic should feel *aspirationally global* while the *content* stays grounded and local
- Think: the Stripe case study if Stripe operated a vegetable delivery fleet in Ludhiana

---

## 2. Color Palette & Roles

### Primary Palette

| Token | Hex | Role |
|---|---|---|
| `--color-bg-primary` | `#0d0d0d` | Main canvas background (deep charcoal, not pure black) |
| `--color-bg-secondary` | `#111318` | Card surfaces, elevated panels |
| `--color-bg-tertiary` | `#1a1f2e` | Subtle section differentiation, nested containers |
| `--color-accent-primary` | `#4ade80` | Emerald green — primary CTA, highlights, active states |
| `--color-accent-secondary` | `#86efac` | Mint green — secondary labels, tags, icons |
| `--color-accent-glow` | `rgba(74, 222, 128, 0.15)` | Glow halos behind mockups and accent elements |
| `--color-accent-gradient-start` | `#4ade80` | Gradient start |
| `--color-accent-gradient-end` | `#22d3ee` | Gradient end (cyan complement) |
| `--color-text-primary` | `#f8fafc` | Main body text |
| `--color-text-secondary` | `#94a3b8` | Captions, metadata, secondary labels |
| `--color-text-muted` | `#475569` | Dividers as text, tertiary info |
| `--color-border` | `rgba(255,255,255,0.08)` | Subtle card borders |
| `--color-border-accent` | `rgba(74, 222, 128, 0.3)` | Highlighted card borders |

### Gradient Recipes

```
// Hero background radial glow
background: radial-gradient(ellipse 80% 60% at 50% 0%, rgba(74,222,128,0.12) 0%, transparent 70%),
            radial-gradient(ellipse 60% 40% at 80% 100%, rgba(34,211,238,0.08) 0%, transparent 70%),
            #0d0d0d;

// Card surface gradient
background: linear-gradient(135deg, #111318 0%, #1a1f2e 100%);
border: 1px solid rgba(255,255,255,0.08);

// Accent text gradient
background: linear-gradient(90deg, #4ade80, #22d3ee);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;

// Mockup glow halo
box-shadow: 0 0 80px rgba(74,222,128,0.2), 0 40px 80px rgba(0,0,0,0.6);
```

### Deprecated Colors (Do Not Use)
- ~~`#9ef01a`~~ — Too aggressive neon; replaced by `#4ade80` emerald
- ~~`#000000`~~ — Pure black; use `#0d0d0d` instead
- ~~Any bright red, orange, or yellow~~ — Out of palette

---

## 3. Typography Rules

### Font Stack
```
--font-display: 'Inter', system-ui, sans-serif;       /* Headings */
--font-body: 'Inter', system-ui, sans-serif;          /* Body */
--font-mono: 'JetBrains Mono', 'Fira Code', monospace; /* Data labels, tokens */
```

> **Note to designer:** Use Inter throughout. Do NOT use condensed/compressed variants. Do NOT use all-caps as a layout technique. Achieve hierarchy through size and weight contrast alone.

### Typographic Scale

| Level | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| **Display XL** | 80–96px | 300 (Light) | 1.0 | -0.04em | Hero slide title only |
| **Display L** | 56–72px | 300–400 | 1.05 | -0.03em | Section opening titles |
| **Heading 1** | 40–48px | 400 (Regular) | 1.1 | -0.02em | Slide main headings |
| **Heading 2** | 28–32px | 500 (Medium) | 1.2 | -0.01em | Subsection headings |
| **Heading 3** | 20–24px | 500 | 1.3 | 0 | Card titles, labels |
| **Body Large** | 17–18px | 400 | 1.7 | 0 | Lead paragraphs, key insight text |
| **Body** | 15–16px | 400 | 1.75 | 0.01em | Standard body copy |
| **Caption** | 12–13px | 400–500 | 1.6 | 0.04em | Metadata, photo captions, data sources |
| **Label/Tag** | 11–12px | 600 | 1.0 | 0.08em | Uppercase tags (use sparingly) |
| **Mono Data** | 13–14px | 400 | 1.5 | 0.02em | Statistics, numbers, code tokens |

### Typography Rules
1. **Never** set display type in bold (700+) — light and regular weights create premium feel
2. **Never** use all-caps for slide titles or section names
3. **Do** use size contrast as the primary hierarchy tool (large hero, small body)
4. **Do** use `--color-accent-primary` as a text accent sparingly (1-2 words per slide max)
5. Line lengths for body: 55–70 characters per line (use column constraints in Figma)
6. Numbers and statistics: use `--font-mono` to make them feel precise and data-forward

---

## 4. Component Styling

### 4.1 Stat Cards
Used for key metrics, research findings, market size figures.

```
Background: linear-gradient(135deg, #111318, #1a1f2e)
Border: 1px solid rgba(255,255,255,0.08)
Border-radius: 16px
Padding: 32px
Top accent bar: 2px solid #4ade80 (top edge only, full width)

Stat number: 48–64px, font-weight 300, color #f8fafc, font-mono
Stat label: 13px, font-weight 500, color #94a3b8, letter-spacing 0.06em, uppercase
Description: 15px, font-weight 400, color #94a3b8
```

### 4.2 Phone Mockup Frame
Used in prototype and UI screens sections.

```
Device: iPhone 15 Pro frame (393×852px canvas ratio)
Frame color: Titanium black (#1a1a1a)
Frame border-radius: 47px
Screen inset: 2px
Drop shadow: 0 60px 120px rgba(0,0,0,0.7), 0 0 0 1px rgba(255,255,255,0.1)
Glow halo: radial-gradient ellipse centered behind phone,
           rgba(74,222,128,0.15) inner, transparent outer, 300px radius
Background behind phone: dark charcoal with subtle gradient
Tilt angle for hero mockup: 0° (dead center, no tilt — Athlevo style)
Multiple phones: slight Y-offset cascade, no rotation
```

### 4.3 Section Tag / Eyebrow Label
Small uppercase label above section titles.

```
Font: 11px, weight 600, letter-spacing 0.1em, color #4ade80
Optional: preceded by a 16px horizontal rule (1px, #4ade80, opacity 0.6)
Margin-bottom: 12px
```

### 4.4 Research / Insight Cards
Full-width or grid cards for research findings, personas.

```
Background: #111318
Border: 1px solid rgba(255,255,255,0.08)
Border-radius: 20px
Padding: 40px
Hover state (for interactive Figma prototypes): border-color rgba(74,222,128,0.3)
Icon area: 48px × 48px circle, background rgba(74,222,128,0.1), icon color #4ade80
```

### 4.5 Journey Map Row
Used in User Journey section.

```
Step circle: 40px diameter, background rgba(74,222,128,0.15),
             border 1.5px solid #4ade80, color #4ade80, font 14px 600
Connector line: 1px solid rgba(255,255,255,0.1), dashed
Row background: transparent
Hover: background rgba(255,255,255,0.03)
```

### 4.6 Color Token Chip
Used in Design System slide.

```
Chip: 48px × 48px square, border-radius 10px
Label below: 12px mono, color #94a3b8
Hex below label: 11px mono, color #475569
Group label: 13px medium, color #f8fafc
```

### 4.7 Divider / Section Separator
```
Height: 1px
Background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent)
Margin: 80px 0
```

### 4.8 Quote / Insight Callout
```
Left border: 3px solid #4ade80
Padding-left: 24px
Quote text: 22–26px, weight 300, color #f8fafc, line-height 1.5
Attribution: 13px, color #94a3b8, margin-top 12px
Background: rgba(74,222,128,0.03)
Border-radius: 0 12px 12px 0
```

---

## 5. Layout Principles

### Grid & Canvas
```
Slide canvas: 1920 × 1080px (16:9 — standard presentation)
Alternate format: 1440 × 1024px (web-style scroll deck)
Content max-width: 1200px (centered with auto margins)
Column grid: 12 columns, 24px gutter, 120px side margins
```

### Spacing Scale (8pt system)
```
4px   — micro (icon gaps)
8px   — xs (inline spacing)
16px  — sm (component internal padding)
24px  — md (card padding compact)
32px  — lg (card padding standard)
48px  — xl (section internal spacing)
64px  — 2xl (between major content blocks)
80px  — 3xl (section top/bottom padding)
120px — 4xl (hero vertical padding)
```

### White Space Philosophy
- Each slide communicates ONE idea. If two ideas compete, split into two slides.
- Resist the urge to fill empty space — the Athlevo aesthetic breathes
- Content should occupy 50–60% of slide real estate; the rest is intentional void
- Ethnographic photos get full bleed treatment — let them dominate

---

## 6. Depth & Elevation System

| Layer | Surface | Shadow | Use |
|---|---|---|---|
| **Base** | `#0d0d0d` | None | Slide background |
| **Level 1** | `#111318` | `0 1px 3px rgba(0,0,0,0.3)` | Cards, panels |
| **Level 2** | `#1a1f2e` | `0 4px 16px rgba(0,0,0,0.4)` | Modals, overlays |
| **Level 3** | `#0d0d0d` + border | `0 20px 60px rgba(0,0,0,0.5)` | Phone mockups |
| **Accent Glow** | Transparent | `0 0 80px rgba(74,222,128,0.2)` | Accent focal points |

---

## 7. Do's and Don'ts

### Do
- ✅ Use light-weight type (300–400) for headings to signal premium quality
- ✅ Let ethnographic photography breathe at full-bleed with subtle dark overlay
- ✅ Use the emerald green accent to highlight the single most important element per slide
- ✅ Maintain consistent left-alignment for body content; center-align for hero moments
- ✅ Use gradient border cards to differentiate key insight panels
- ✅ Present phone mockups on gradient backgrounds with glow halos
- ✅ Round all numbers for callout stats (₹1.2Cr not ₹1,23,456)
- ✅ Separate data from narrative — never put paragraph text inside a stat card

### Don't
- ❌ Never use bold (700+) for slide titles
- ❌ Never use all-caps for section headings or slide titles
- ❌ Never use `#000000` pure black — always `#0d0d0d` minimum
- ❌ Never use `#9ef01a` neon green — use `#4ade80` emerald instead
- ❌ Never place text directly on a photograph without a dark scrim (min 40% opacity)
- ❌ Never crowd a slide with more than 3 content blocks
- ❌ Never use drop shadows on text
- ❌ Never mix more than 2 type sizes in a single text block
- ❌ Never use decorative borders, gradients on buttons, or skeuomorphic elements
- ❌ Never animate data (this is a static deck — imply motion through composition)

---

## 8. Responsive / Multi-format Behavior

| Format | Canvas | Notes |
|---|---|---|
| **Presentation (16:9)** | 1920×1080px | Primary deliverable |
| **Web scroll (desktop)** | 1440px wide | Each slide = 100vh section |
| **PDF export** | A4 landscape | Scale-down from 1920px, keep margins |
| **Mobile web** | 390px | Stack all columns, 24px side padding |

For the Figma file: design at 1920×1080px. Include a 1440px-wide artboard variant for at least the Hero, Overview, and Design System slides.

---

## 9. Agent / Designer Quick Reference

### Color Quick Reference
```
Canvas:        #0d0d0d
Cards:         #111318 → #1a1f2e
Accent:        #4ade80
Accent light:  #86efac
Cyan pair:     #22d3ee
Text:          #f8fafc
Subtext:       #94a3b8
Muted:         #475569
Border:        rgba(255,255,255,0.08)
Glow:          rgba(74,222,128,0.15)
```

### Typography Quick Reference
```
Hero title:    Inter 80px / weight 300 / -0.04em
Section title: Inter 56px / weight 300 / -0.03em
Slide heading: Inter 40px / weight 400 / -0.02em
Subheading:    Inter 24px / weight 500
Body:          Inter 16px / weight 400 / line-height 1.75
Caption:       Inter 13px / weight 400 / color #94a3b8
Mono stat:     JetBrains Mono 48px / weight 300
```

### Figma Prompt (for AI Figma plugins)
> "Design a dark UX case study slide in the style of a premium SaaS product — deep charcoal `#0d0d0d` background, Inter typeface at light weight (300–400), emerald green `#4ade80` accent sparingly, subtle card surfaces `#111318` with `1px rgba(255,255,255,0.08)` borders, 16–20px border-radius on all cards. No bold text. No all-caps headings. Generous white space. Phone mockups with soft green glow halos. Content: [INSERT SLIDE CONTENT]."

---

*See `SLIDES.md` for the complete 17-slide breakdown with layout specs, content, and visual direction per slide.*
*See `preview.html` for the interactive design system catalog.*
