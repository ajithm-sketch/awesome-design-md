# Design System Inspired by Behance

## 1. Visual Theme & Atmosphere

Behance is Adobe's creative portfolio platform — a visual-first discovery network where the work speaks louder than the chrome. The design language is deliberately understated: a clean white canvas on light mode and a deep near-black (`#191919`) on dark mode, both engineered to keep the focus on the creative work showcased in the masonry grid.

The identity is anchored by a signature **Electric Blue** (`#0057ff`) — a bold, confident accent that functions as the exclusive action color across all interactive states: links, buttons, highlights, and focus rings. Everything else recedes into a structured greyscale, creating a museum-wall aesthetic where art (user projects) is the visual centerpiece.

Typography is built on **Acumin Pro** (Adobe's own typeface), a geometric neo-grotesque drawn for maximum legibility at small sizes. Acumin Pro Wide is reserved for larger headings, lending a lateral expansiveness to hero content. The fallback stack is `'Helvetica Neue', Helvetica, Arial, sans-serif` — a reliable web-safe chain that preserves the clean geometric intention.

The platform has two distinct modes with full semantic token mapping: light (white surfaces, dark text) and dark (near-black surfaces, white text), with consistent blue accent in both. Pro membership features a distinct gradient identity: `45deg, #0088fd → #003bff → #001faa` — a vivid electric-indigo sweep differentiating premium content.

**Key Characteristics:**
- Museum-wall aesthetic: neutral chrome, vibrant artwork
- Acumin Pro (Adobe type) as primary typeface; Acumin Pro Wide for displays
- Electric Blue (`#0057ff`) as the singular, assertive brand accent
- Masonry grid as the primary layout pattern — infinite scrollable discovery
- Full dual-mode (light/dark) with complete semantic token system
- Pro tier distinguished by blue electric-indigo gradient buttons
- Pill-shaped buttons (50px radius) for primary actions; 3px–4px for utility
- Subtle shadows: 2px–8px elevation, very low opacity overlays

## 2. Color Palette & Roles

### Brand Accent
- **Electric Blue** (`#0057ff`): The one and only action color. All CTAs, links, active states, focus rings, badge highlights. Represents Behance's singular design signature.
- **Blue Dark** (`#003ecb`): Hover state for Electric Blue interactive elements.
- **Blue Deeper** (`#0035a8`): Active/pressed state.

### Blue Scale (from CSS tokens)
- **Blue-100** (`rgb(245, 248, 255)`): Lightest blue tint, hover backgrounds, tag chips
- **Blue-150** (`rgb(235, 241, 255)`): Secondary blue tint
- **Blue-200** (`rgb(224, 234, 255)`): Accent secondary background (light mode)
- **Blue-300** (`rgb(191, 210, 255)`): Accent border/divider tint
- **Blue-400** (`rgb(98, 146, 255)`): Mid-range blue for illustrations
- **Blue-450** (`rgb(20, 106, 255)`): Near-brand intermediate
- **Blue-500** (`rgb(0, 87, 255)`) → `#0057ff`: Brand accent (primary)
- **Blue-700** (`rgb(0, 62, 203)`): Hover
- **Blue-800** (`rgb(0, 47, 154)`): Active
- **Blue-900** (`rgb(15, 33, 77)`): Dark surface in blue tones

### Greyscale Surfaces
- **White** (`#ffffff`): Primary background in light mode
- **Grey-50** (`rgb(249, 249, 249)`) → `#f9f9f9`: Secondary surface (light)
- **Grey-100** (`rgb(240, 240, 240)`) → `#f0f0f0`: Tertiary surface / hover background
- **Grey-200** (`rgb(236, 236, 236)`) → `#ececec`: Borders in light mode (primary)
- **Grey-300** (`rgb(232, 232, 232)`) → `#e8e8e8`: Dividers, input borders
- **Grey-400** (`rgb(205, 205, 205)`) → `#cccccc`: Disabled borders, muted lines
- **Grey-500** (`rgb(144, 144, 144)`) → `#909090`: Disabled text, icon subtle
- **Grey-600** (`rgb(112, 112, 112)`) → `#707070`: Secondary text
- **Grey-650** (`rgb(89, 89, 89)`) → `#595959`: Secondary-contrast text
- **Grey-700** (`rgb(71, 71, 71)`) → `#474747`: Dark text on light, borders on dark
- **Grey-800** (`rgb(48, 48, 48)`) → `#303030`: Inverted button background; dark surface
- **Grey-900** (`rgb(25, 25, 25)`) → `#191919`: Primary background in dark mode; all body text

### Semantic Tokens
- **Text Primary**: `#191919` (light) / `#ffffff` (dark)
- **Text Secondary**: `#707070` (light) / `#909090` (dark)
- **Text Accent**: `#0057ff` (both modes)
- **Text Disabled**: `#909090` (both modes)
- **Text Error**: `rgb(208, 13, 0)` → `#d00d00`
- **Background Primary**: `#ffffff` (light) / `#191919` (dark)
- **Background Secondary**: `#f9f9f9` (light) / `#303030` (dark)
- **Background Tertiary**: `#ececec` (light) / `#474747` (dark)
- **Border Primary**: `#e8e8e8` (light) / `#474747` (dark)
- **Border Accent**: `#0057ff` (both modes)

### State & Functional Colors
- **Error/Warning Red**: `rgb(208, 13, 0)` → `#d00d00`
- **Success Green**: `rgb(26, 131, 22)` → `#1a8316`
- **Warning Orange**: `rgb(249, 124, 0)` → `#f97c00`
- **Ghost Dark**: `rgba(0, 0, 0, 0.65)` — project cover overlay
- **Ghost Light**: `rgba(255, 255, 255, 0)` → transparent-to-white gradient
- **Pro Gradient**: `linear-gradient(45deg, #0088fd 0%, #003bff 50%, #001faa 100%)`

## 3. Typography Rules

### Font Family
- **Primary (Display & Body)**: `'acumin-pro', 'Acumin Pro', 'Helvetica Neue', Helvetica, Arial, sans-serif`
- **Wide (Headings)**: `'acumin-pro-wide', 'Acumin Pro Wide', 'Helvetica Neue', Helvetica, Arial, sans-serif`
- **UI/System (Adobe elements)**: `'adobe-clean', 'Adobe Clean', 'Helvetica Neue', Helvetica, Arial, sans-serif`

### Font Weight System
| Token | Value | Usage |
|-------|-------|-------|
| `--be-font-weight-light` | 300 | Captions, tertiary labels |
| `--be-font-weight-normal` | 400 | Body text, descriptions |
| `--be-font-weight-semibold` | 600 | Navigation, labels, button text |
| `--be-font-weight-bold` | 700 | Section headings, emphasis |
| `--be-font-weight-black` | 800 | Hero display text |
| `--be-font-weight-extra-bold` | 900 | Maximum impact (rare) |

### Hierarchy

| Role | Font | Size | Weight | Notes |
|------|------|------|--------|-------|
| Hero Display | Acumin Pro Wide | 64px (4rem) | 800 | `--be-font-size-8` — feature headlines |
| Large Heading | Acumin Pro Wide | 44px (2.75rem) | 700 | `--be-font-size-7` — section titles |
| Heading | Acumin Pro | 22px | 700 | Card titles, dialog headings |
| Sub-heading | Acumin Pro | 18px | 600 | `--be-font-size-300` / `--be-font-size-5-5` |
| Body Large | Acumin Pro | 16px (1rem) | 400 | `--be-font-size-200` — primary reading text |
| Body Default | Acumin Pro | 15px | 400 | `--be-font-size-150` — most UI labels |
| Body Small | Acumin Pro | 14px | 400 | `--be-font-size-100` — secondary labels |
| Caption / Meta | Acumin Pro | 13px | 400 | `--be-font-size-2-5` — timestamps, counts |
| Label Small | Acumin Pro | 12px (0.75rem) | 400 | `--be-font-size-50` / `--be-font-size-2` |
| Micro | Acumin Pro | 11px | 400 | `--be-font-size-40` — badges, tags |
| Tiny | Acumin Pro | 10px | 400 | `--be-font-size-1` → 0.625rem |

### Principles
- **Acumin Pro everywhere**: Adobe's proprietary geometric neo-grotesque is the sole typeface family. Its optical neutrality ensures the platform recedes behind the creative work.
- **Acumin Pro Wide for scale**: Wider letterforms are reserved for display contexts (hero banners, section titles), adding presence without needing weight.
- **Semibold (600) as the action weight**: Buttons, navigation links, interactive labels all use 600 — clearly legible without shouting.
- **No negative tracking**: Unlike many modern design systems, Behance uses standard tracking throughout. The clean geometric letterforms of Acumin don't require tightening.
- **15px as the base**: The default body size (15px) is slightly below the typical 16px baseline, creating a denser information display appropriate for a discovery grid platform.

## 4. Component Stylings

### Buttons

**Primary (Blue Solid)**
- Background: Electric Blue (`#0057ff`)
- Text: White (`#ffffff`), weight 600
- Padding: `6px 20px` or `8px 18px`
- Radius: `50px` (pill) — the signature Behance button shape
- Hover: Blue-700 (`#003ecb`)
- Active: Blue-800 (`#002f9a`)
- Focus: `box-shadow: 0 0 0 3px rgba(0, 87, 255, 0.3)` (blue ring)

**Secondary / Outline**
- Background: transparent
- Border: 1px solid `#e8e8e8` (light) / `#474747` (dark)
- Text: `#191919` (light) / `#ffffff` (dark), weight 600
- Radius: `50px` (pill)
- Hover: Background `#f0f0f0` (light) / `#303030` (dark)

**Inverted / Dark Fill**
- Background: `#303030` (dark surface)
- Text: `#ffffff`, weight 600
- Radius: `50px`
- Hover: `#474747`

**Ghost (Overlay)**
- Background: `rgba(0, 0, 0, 0.65)`
- Text: `#ffffff`, weight 600
- Radius: `50px` or `3px`
- Hover: `rgba(0, 0, 0, 0.80)`
- Active: `rgba(0, 0, 0, 0.95)`
- Used on project cover image overlays

**Pro / Premium**
- Background: `linear-gradient(45deg, #0088fd 0%, #003bff 50%, #001faa 100%)`
- Text: `#ffffff`, weight 600
- Radius: `50px`
- Reserved for upgrade prompts and premium actions

**Confirmation/Danger**
- Background: Error Red (`#d00d00`)
- Text: `#ffffff`
- Radius: `50px`

**Button Sizing**
- Max height: `35px` for standard buttons
- Icon buttons: `border-radius: 50%` (circle), typically 32px–40px square

### Cards & Project Tiles

**Project Cover**
- Aspect ratio: variable, typically 4:3 or 3:2
- Background placeholder: `#f0f0f0` (light) / `#303030` (dark)
- On hover: Ghost overlay `rgba(0, 0, 0, 0.65)` fades in with action icons
- Border radius: `3px`–`4px` (subtle, not rounded)
- No border — cards float without chrome

**Project Card (Full)**
- White background (`#ffffff`) in light mode
- Shadow: `0 2px 4px rgba(0,0,0,0.16)` (lifted surface)
- Radius: `3px`–`4px`
- Title: 15px–16px, weight 600, `#191919`
- Owner name: 13px, weight 400, `#707070`
- Appreciation count: 11px–12px, `#707070`

### Navigation / Header

- Background: `#ffffff` (light) / `#191919` (dark)
- Border bottom: 1px solid `#e8e8e8` (light) / `#303030` (dark)
- Height: ~60px
- Logo: Behance wordmark in `#191919` (light) / `#ffffff` (dark)
- Nav links: 15px Acumin Pro, weight 600, `#191919` / `#ffffff`
- Active/hover link: Electric Blue (`#0057ff`)
- Search bar: prominent, centered in nav on desktop
- CTA (Post Work): Blue solid pill button

### Search Bar

- Background: `#f0f0f0` (light) / `#303030` (dark)
- Border: 1px solid `#e8e8e8` (light), transparent (dark)
- Border radius: `50px` (pill-shaped search)
- Text: 15px Acumin Pro, `#191919` / `#ffffff`
- Placeholder: `#909090`
- Focus border: `#0057ff`
- Icon: magnifier, `#707070`

### Tags / Chips

- Background: `#f0f0f0` (light) / `#303030` (dark)
- Text: 12px Acumin Pro, `#191919` / `#ffffff`, weight 400
- Radius: `50px` (pill)
- Hover background: `#e8e8e8` (light) / `#474747` (dark)
- Active: Blue-200 background (`rgb(224, 234, 255)`), blue text

### Inputs

- Background: `#ffffff` (light) / `#191919` (dark)
- Border: 1px solid `#cccccc` → `#e8e8e8` (light) / `#474747` (dark)
- Border radius: `4px`
- Text: 15px Acumin Pro, `#191919` / `#ffffff`
- Placeholder: `#909090`
- Hover border: `#707070`
- Focus border: `#0057ff` (blue accent) with optional `box-shadow: 0 0 0 3px rgba(0,87,255,0.2)`
- Error border: `#d00d00` with label in red
- Disabled: `#909090` text, `#cccccc` border

### Tooltips

- Background: `#191919` (primary tooltip)
- Text: `#ffffff`, 12px–13px
- Radius: `3px`–`4px`
- Shadow: `0 1px 5px rgba(0,0,0,0.3)`

### Dropdowns / Menus

- Background: `#ffffff` (light) / `#191919` (dark)
- Border: 1px solid `#e8e8e8` / `#303030`
- Shadow: `0 5px 20px rgba(25,25,25,0.3)` (light mode)
- Item height: ~35px
- Item hover: Blue background (`#0057ff`), white text
- Item selected: Blue text (`#0057ff`), no background
- Radius: `4px`

### Pro Badge

- Background: `linear-gradient(45deg, #0088fd 0%, #003bff 50%, #001faa 100%)`
- Text: `#ffffff`, 11px–12px, weight 600
- Radius: `2px`–`3px`

## 5. Layout Principles

### Spacing System (4px base, rem-based)
| Token | Value | px equiv |
|-------|-------|----------|
| `--be-sp-1` | 0.25rem | 4px |
| `--be-sp-2` | 0.5rem | 8px |
| `--be-sp-3` | 0.75rem | 12px |
| `--be-sp-4` | 1rem | 16px |
| `--be-sp-5` | 1.25rem | 20px |
| `--be-sp-6` | 1.5rem | 24px |
| `--be-sp-7` | 1.75rem | 28px |
| `--be-sp-8` | 2rem | 32px |
| `--be-sp-9` | 2.25rem | 36px |
| `--be-sp-10` | 2.5rem | 40px |
| `--be-sp-12` | 3rem | 48px |
| `--be-sp-16` | 4rem | 64px |
| `--be-sp-20` | 5rem | 80px |
| `--be-sp-24` | 6rem | 96px |

### Grid & Container
- **Masonry grid**: The defining layout pattern. Project tiles arranged in multi-column waterfall — typically 4–6 columns on desktop, 2–3 on tablet, 1–2 on mobile
- **Gap between tiles**: 12px–20px (consistent both horizontal and vertical)
- **Max container width**: fluid, typically 1400px–1600px centered
- **Header padding**: 0 24px (fixed), with centered search
- **Content padding**: `0 var(--be-sp-6)` (24px) on sides

### Whitespace Philosophy
- **Tile-first density**: Behance packs projects tightly to maximize discovery. Whitespace is minimal and functional, not atmospheric.
- **Let the work breathe**: Zero chrome decoration on project tiles. No colored backgrounds, no decorative borders.
- **Consistent gutter rhythm**: The masonry grid gap is the primary spatial unit — predictable, repeatable.

### Border Radius Scale
| Token | Value | Usage |
|-------|-------|-------|
| `--be-border-radius-1` | 0.25rem (4px) | Inputs, utility chips |
| `--be-border-radius-1-25` | 0.313rem (5px) | Small badges |
| `--be-border-radius-1-5` | 0.375rem (6px) | Dropdowns, cards |
| `--be-border-radius-2` | 0.5rem (8px) | Panels |
| `--be-border-radius-2-5` | 0.625rem (10px) | Modals |
| `--be-border-radius-3` | 0.75rem (12px) | Dialog edges |
| `--be-border-radius-5` | 1.25rem (20px) | Tags, pills (medium) |
| `--be-border-radius-7-5` | 1.875rem (30px) | Large pill CTAs |
| `--be-border-radius-25` | 6.25rem (100px) | Full pill (search bar, buttons) |

## 6. Depth & Elevation

| Level | Shadow | Use |
|-------|--------|-----|
| Flat | none | Page backgrounds, masonry tiles |
| Subtle (1) | `0 2px 4px rgba(0,0,0,0.16)` | Project cards, list items |
| Surface (2) | `0 3px 8px rgba(25,25,25,0.3)` | Floating panels, dropdowns |
| Elevated (3) | `0 5px 20px rgba(25,25,25,0.3)` | Modals, popovers |
| Ring Focus | `0 0 0 1px var(--be-border-tertiary), 0 0 0 3px rgba(0,87,255,0.3)` | Focus indicators |

**Shadow Philosophy**: Behance uses shadows sparingly and with low opacity. The primary depth signal is **background contrast** — the `#f9f9f9` vs `#ffffff` hierarchy, and the dark overlay on project images. Shadows are additive, never dramatic.

**Overlay System for Project Covers**:
- Gradient overlay on hover: `linear-gradient(to bottom, transparent 0%, rgba(0,0,0,0.6) 100%)`
- Solid ghost overlay: `rgba(0, 0, 0, 0.65)` for action button containers on images

## 7. Do's and Don'ts

### Do
- Use Electric Blue (`#0057ff`) exclusively for all interactive actions — links, buttons, active states, focus rings
- Apply Acumin Pro for all text; Acumin Pro Wide for display headings
- Use `50px` border-radius pill on all primary action buttons (Post Work, Follow, Appreciate)
- Keep project tiles borderless with only a subtle `0 2px 4px rgba(0,0,0,0.16)` shadow
- Apply ghost dark overlay `rgba(0,0,0,0.65)` on project images for hover action states
- Maintain strict light/dark mode semantic token usage — never hardcode hex values in components
- Use the Pro blue gradient `linear-gradient(45deg, #0088fd, #003bff, #001faa)` only for premium/upgrade contexts
- Set font-weight 600 for all button text, navigation links, and interactive labels

### Don't
- Don't use any color other than Electric Blue (`#0057ff`) for interactive elements — no purple, no orange CTAs
- Don't round project image thumbnails aggressively — max `3px`–`4px` radius preserves the editorial feel
- Don't add decorative colors to the page chrome — the interface is neutral to spotlight the creative work
- Don't use Acumin Pro Wide below 22px — its wide proportions become awkward at small sizes
- Don't mix the Pro gradient with standard blue actions — the gradient is a premium differentiator
- Don't add heavy drop shadows — max `0 5px 20px` with low opacity is the ceiling
- Don't use font-weight 400 for buttons or nav — use 600 minimum for interactive text
- Don't increase body line-height above 1.5 — Behance uses compact, information-dense line heights

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <600px | 1–2 column grid, stacked nav, search collapsed |
| Tablet | 600–900px | 2–3 column grid, condensed nav |
| Small Desktop | 900–1200px | 3–4 column grid, full nav |
| Desktop | 1200–1440px | 4–5 column grid, standard layout |
| Large Desktop | 1440px+ | 5–6 column grid, maximum container |

### Collapsing Strategy
- **Masonry grid**: Columns collapse from 5→4→3→2→1 as viewport narrows
- **Navigation**: Search bar collapses to icon on mobile; full search prominent on desktop
- **Buttons**: Maintain `50px` radius pill shape at all sizes; only width adapts
- **Project tiles**: Maintain aspect ratio at all sizes; no fixed heights
- **Touch targets**: Minimum 35px height for all buttons; icon buttons minimum 40px×40px

## 9. Agent Prompt Guide

### Quick Color Reference
- Brand Accent: `#0057ff` (Electric Blue)
- Text Primary: `#191919` (dark mode background)
- White: `#ffffff`
- Grey Scale: `#f9f9f9`, `#f0f0f0`, `#e8e8e8`, `#cccccc`, `#909090`, `#707070`, `#474747`, `#303030`, `#191919`
- Pro Gradient: `linear-gradient(45deg, #0088fd 0%, #003bff 50%, #001faa 100%)`
- Error: `#d00d00`

### Example Component Prompts
- "Create a Behance-style project grid: masonry layout, 4 columns, 12px gap, project cards with `border-radius: 3px`, no borders, subtle `0 2px 4px rgba(0,0,0,.16)` shadow, hover state showing `rgba(0,0,0,0.65)` ghost overlay."
- "Design a Behance navigation bar: white background, 1px `#e8e8e8` bottom border, height 60px, centered pill search bar with `50px` radius and `#f0f0f0` background, Electric Blue CTA button 'Post Work' on the right."
- "Build a Behance-style primary button: background `#0057ff`, white text at 15px Acumin Pro weight 600, padding `6px 20px`, `border-radius: 50px` (pill), hover `#003ecb`, focus ring `box-shadow: 0 0 0 3px rgba(0,87,255,0.3)`."
- "Create a tag chip: `#f0f0f0` background, `#191919` text, 12px Acumin Pro, `border-radius: 50px`, `4px 10px` padding. Active: `rgb(224,234,255)` background, `#0057ff` text."
- "Design a Pro upgrade button: `linear-gradient(45deg, #0088fd 0%, #003bff 50%, #001faa 100%)` background, white 15px weight 600 text, `border-radius: 50px`, `8px 18px` padding."

### Iteration Guide
1. Neutral chrome is mandatory — never add decorative colors to nav, sidebar, or background
2. Every action = Electric Blue (`#0057ff`). No exceptions.
3. All CTA buttons are pills (`border-radius: 50px`)
4. Project tiles are borderless with only a 2px shadow — they must feel like floating photographs
5. Dark mode = flip semantic tokens; Electric Blue accent stays identical in both modes
6. The masonry grid is the soul of the layout — content density over whitespace
