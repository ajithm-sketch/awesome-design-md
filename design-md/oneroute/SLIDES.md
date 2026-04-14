# OneRoute — 17-Slide Case Study Breakdown
## Figma Designer Brief: Layout, Content & Visual Direction

> **How to read this document:**
> Each slide entry contains: (1) Slide title, (2) Layout description, (3) Content summary, (4) Visual direction notes. Design all slides at **1920 × 1080px** on a **`#0d0d0d`** canvas. Apply the full design system from `DESIGN.md` throughout.

---

## SLIDE 01 — Hero / Cover

**Slide Title:** `OneRoute`
**Subtitle (eyebrow):** `UX Case Study · 2024`

### Layout Description
Full-bleed hero. Centered composition. Single focal element: the product wordmark + tagline. No imagery. Background uses the radial glow gradient recipe from `DESIGN.md`. Two faint concentric ellipse rings (stroke: `rgba(74,222,128,0.06)`) emanate from center like a radar pulse — purely decorative, suggesting routes/networks.

```
[Top navigation bar — Case Study · OneRoute · 2024]

[Centered content block, vertically centered with slight upward bias]

  EYEBROW LABEL:
  "Logistics Infrastructure · India · 2024"
  (11px, Inter 600, #4ade80, letter-spacing 0.1em)

  MAIN TITLE:
  "OneRoute"
  (88px, Inter 300, #f8fafc, -0.04em tracking)

  TAGLINE:
  "Route-based goods mobility for India's
   last-mile commerce ecosystem"
  (22px, Inter 300, #94a3b8, line-height 1.5)

  DIVIDER: thin horizontal 1px line, #4ade80, 80px wide, centered, mt-48

  META ROW (below divider):
  "Strategy · Research · UX Design · Business Model"
  (12px, Inter 500, #475569, letter-spacing 0.06em)

[Bottom left]: Case Study No. 001
[Bottom right]: Alampur → Sector 24
```

### Visual Direction Notes
- Background: full radial glow centered at top-center — `rgba(74,222,128,0.12)` bleeding into `#0d0d0d`
- Two ellipse rings: `rgba(74,222,128,0.04)` stroke, no fill, centered on the glow origin
- The word "OneRoute" should feel monumental but light — Inter Light 300, not condensed
- No photography, no illustrations, no mockups on this slide
- The word "Route" in "OneRoute" can receive the accent gradient text treatment (green→cyan)
- Bottom corners: 13px caption text, `#475569`, aligned to layout margins

---

## SLIDE 02 — Project Overview

**Slide Title:** `Overview`
**Purpose:** Orient the viewer — what was built, for whom, why it matters

### Layout Description
Two-column asymmetric split (60/40). Left: narrative overview. Right: 4 stat cards in a 2×2 grid.

```
LEFT COLUMN (60%):
  EYEBROW: "The Project"

  HEADING (40px, weight 400):
  "Designing the infrastructure
   layer for India's daily
   goods economy"

  BODY (16px, weight 400, #94a3b8, max 620px wide):
  "OneRoute is a route-based logistics platform designed
   to serve small-format vendors — vegetable sellers,
   dairy distributors, mithai shop owners — operating
   between Alampur and Sector 24 market. The platform
   replaces ad-hoc, unreliable morning pickups with
   scheduled, subscription-based capacity on a shared
   EV fleet running fixed daily routes."

  TAGS ROW:
  [Strategy] [Research] [Service Design] [Business Model]
  (pill tags: 11px, Inter 600, #4ade80 text, rgba(74,222,128,0.1) bg, 8px border-radius)

RIGHT COLUMN (40%):
  2×2 STAT CARD GRID:

  Card 1: "₹2.1Cr" / "Addressable monthly revenue" / "Sector 24 corridor"
  Card 2: "340+" / "Daily vendor touchpoints" / "Alampur → Sector 24"
  Card 3: "3" / "Subscription tiers" / "Starter · Pro · Enterprise"
  Card 4: "90 Days" / "Validation runway" / "Phased pilot plan"
```

### Visual Direction Notes
- Stat cards: use the `Level 1` surface style from DESIGN.md — `#111318` bg, gradient to `#1a1f2e`, `1px rgba(255,255,255,0.08)` border, top accent bar `2px #4ade80`
- Stat numbers in JetBrains Mono, 48px, weight 300
- Left column heading spans 3 lines intentionally — do not try to condense it
- Tags are non-interactive decorative pills
- Bottom of slide: thin gradient divider

---

## SLIDE 03 — Problem Statement

**Slide Title:** `The Problem`
**Purpose:** Define the core tension OneRoute solves

### Layout Description
Single-focus slide. Large centered problem statement with three supporting problem pillars below.

```
[Full slide, centered content block, ~800px wide]

EYEBROW: "Problem Statement"

DISPLAY HEADING (64px, weight 300, centered):
"India's daily goods vendors run on
 trust, timing, and prayer —
 never on reliable infrastructure."

[Thin accent line, 120px, #4ade80, centered, mt-32 mb-48]

THREE PILLARS (horizontal row, equal width cards):

  Pillar 1:
  Icon: clock with X (40px, #4ade80)
  Heading: "No Schedule Reliability"
  Body: "Vendors miss market windows due to inconsistent
         pickup times. A 30-minute delay costs a day's
         spoilage for perishable goods."

  Pillar 2:
  Icon: broken chain link
  Heading: "Fragmented Supply Chain"
  Body: "No shared infrastructure exists between
         Alampur producers and Sector 24 retailers.
         Each vendor negotiates individual transport
         arrangements daily."

  Pillar 3:
  Icon: rising graph with instability
  Heading: "Unpredictable Cost Structure"
  Body: "Variable per-trip pricing prevents cash flow
         planning. Small vendors can't absorb cost
         volatility on ₹800–2,400 daily margins."
```

### Visual Direction Notes
- The display heading is the hero of this slide — give it maximum breathing room
- The word "prayer" in the heading should be in `#4ade80` accent color to create a subtle punch
- Three pillars: research insight card style, `#111318` bg, subtle border
- Icons: simple 2px stroke style, `#4ade80`, inside a `rgba(74,222,128,0.1)` 48px circle
- No photography — this is a conceptual slide; let the words do the work

---

## SLIDE 04 — Research Approach

**Slide Title:** `Research Methodology`
**Previously:** "Market Insights"

### Layout Description
Split layout: Left 45% = methodology narrative + research methods list. Right 55% = full-bleed ethnographic photograph (Sector 24 market scene) with dark gradient scrim on left edge for text legibility.

```
LEFT PANEL (45%):
  EYEBROW: "User Research & Ethnography"

  HEADING (40px, weight 400):
  "Four weeks inside
   Sector 24 market"

  BODY:
  "We conducted immersive field research across
   four weeks in Sector 24, Ludhiana — observing
   vendor routines from 4:30 AM setup through
   the afternoon lull. Research combined visual
   ethnography, structured vendor interviews,
   and supply chain mapping."

  METHODS LIST (with dot + #4ade80 accent):
  • 23 vendor interviews (12 vegetable, 6 dairy, 5 mithai)
  • 14 days of observational field notes
  • Supply chain route mapping (Alampur–Sector 24)
  • 3 supplier facility visits (Alampur wholesale)
  • Competitor analysis: existing tempo/pickup services

RIGHT PANEL (55%):
  Full-bleed photograph placeholder:
  [Ethnographic market scene — vendors, stalls, morning activity]
  Overlay: dark-to-transparent gradient from left edge
  Caption (bottom-right, 12px, #475569):
  "Sector 24 Market · Field Research · 2024"
```

### Visual Direction Notes
- Photo scrim: `linear-gradient(90deg, #0d0d0d 0%, rgba(13,13,13,0.9) 20%, transparent 100%)`
- The photo should feel documentary — raw, real, slightly desaturated, dark-toned
- Use a color grade: `mix-blend-mode: luminosity` + `opacity: 0.85` if working digitally
- Methods list: each method on its own line, `rgba(74,222,128,0.6)` dot precedes each
- This slide establishes OneRoute's ethnographic credibility — the aesthetic must feel rigorous

---

## SLIDE 05 — Ethnographic Findings

**Slide Title:** `User Research & Ethnographic Findings`
**Previously:** "Market Insights (Visual Ethnography)"

### Layout Description
Masonry-style evidence board. 3 columns × 2 rows of insight cards, each containing a finding category, headline stat, and 2-sentence description. Top of slide: single key quote from field research.

```
TOP CALLOUT (full width):
  Quote card (quote callout style from DESIGN.md):
  "The tempo comes whenever it comes.
   I've been doing this for 19 years.
   That doesn't mean it's good for business."
  — Vegetable vendor, Stall 14, Sector 24 · Field Interview, Day 3

INSIGHT GRID (3 columns × 2 rows):

  [1] "Morning Rush Window"
  "4:30 – 7:00 AM"
  "Peak setup window. Vendors who miss this window lose
   prime placement and morning foot traffic — the highest
   revenue 3-hour block."

  [2] "Average Transport Cost"
  "₹180 / day"
  "Daily per-vendor spend on informal transport. No
   invoice. No receipt. Negotiated fresh each morning."

  [3] "Spoilage Rate (Perishables)"
  "11–18%"
  "Average daily spoilage for vegetable vendors using
   informal transport. Primary cause: timing delays
   and poor vehicle loading practices."

  [4] "Vendor Tenure"
  "9.4 years"
  "Mean years operating at Sector 24 market. High tenure
   signals stable, recurring demand — ideal for
   subscription logistics."

  [5] "Smartphone Penetration"
  "78%"
  "Among surveyed vendors. WhatsApp primary communication
   channel. Low adoption of formal digital booking tools."

  [6] "Preferred Payment Mode"
  "UPI / Cash"
  "62% prefer UPI; 38% cash. No vendor uses credit or
   formal invoicing. Monthly subscription billing is
   a novel concept — requires trust-building."
```

### Visual Direction Notes
- Quote callout: full-width, `rgba(74,222,128,0.03)` bg, `3px #4ade80` left border
- 6 insight cards in equal-height grid: `#111318` bg, `1px rgba(255,255,255,0.08)` border, `16px` border-radius
- Stat number in JetBrains Mono 36px, weight 300, `#f8fafc`
- Category label: 11px, Inter 600, `#4ade80`, uppercase, letter-spacing 0.08em
- Body: 14px, `#94a3b8`
- Grid gap: 16px
- This is a data-dense slide — maintain tightness but don't sacrifice border-radius or padding

---

## SLIDE 06 — User Personas

**Slide Title:** `User Archetypes`
**Purpose:** Define the 3 core vendor profiles OneRoute serves

### Layout Description
Three persona cards, horizontal row, equal width. Each card: avatar (illustrated abstract profile — NOT photographic face), name, role, pain points, goals, quote.

```
THREE PERSONA CARDS (equal width, full slide height minus 120px padding):

CARD 1 — "The Veteran Vendor"
  Avatar: abstract circular avatar, warm tone, letter "R"
  Name: Ramesh K.
  Role: Vegetable vendor, Stall 7, Sector 24
  Tenure: 22 years
  Daily Revenue: ₹2,800–4,200
  Pain: "Transport is my biggest gamble every morning"
  Goal: Predictable 5 AM arrival. No negotiation. Fixed cost.
  Tech comfort: Moderate — WhatsApp heavy user
  Tag: [STARTER TIER — most likely]

CARD 2 — "The Scale-Up Supplier"
  Avatar: abstract circular avatar, cool tone, letter "P"
  Name: Priya Dairy Co.
  Role: Dairy distributor, 4 market points
  Tenure: 11 years
  Daily Volume: 180–220 litres
  Pain: "I need two vehicles but can never guarantee one"
  Goal: Multi-point delivery, cold-chain continuity
  Tech comfort: High — uses Khatabook, UPI
  Tag: [PRO TIER — primary target]

CARD 3 — "The Festival Surge Seller"
  Avatar: abstract circular avatar, neutral tone, letter "A"
  Name: Anand Sweets
  Role: Mithai shop, seasonal surge model
  Tenure: 6 years
  Peak Season: Diwali, Holi, Eid (+340% volume)
  Pain: "Festival seasons break my supply chain every time"
  Goal: Flexible surge capacity without penalty pricing
  Tech comfort: Low — prefers phone call booking
  Tag: [ENTERPRISE TIER — capacity burst use case]
```

### Visual Direction Notes
- Cards: `#111318` bg with `linear-gradient(135deg, #111318, #1a1f2e)`, `1px rgba(255,255,255,0.08)` border
- Avatar circles: 64px, gradient bg (`rgba(74,222,128,0.15)` to `rgba(34,211,238,0.1)`), letter in Inter 600 24px `#4ade80`
- Pain point text: italic, `#94a3b8`
- Tier tag: pill, `rgba(74,222,128,0.1)` bg, `#4ade80` text, 11px 600
- Card top: thin `2px #4ade80` bar, full width
- Name: 20px Inter 500
- Role/meta: 13px `#94a3b8`

---

## SLIDE 07 — User Journey Map

**Slide Title:** `Vendor Journey Map`
**Purpose:** Show the end-to-end vendor experience — before and after OneRoute

### Layout Description
Horizontal journey timeline, full slide width. Two rows: AS-IS (current state, top) and TO-BE (with OneRoute, bottom). 6 journey stages across columns.

```
STAGE COLUMNS (6 equal):
  [1] Discovery  [2] Booking  [3] Preparation  [4] Pickup  [5] Transit  [6] Market Arrival

AS-IS ROW (top, label "Before OneRoute"):
  Stage markers: filled circles, #475569 color
  Stage labels: 13px, #94a3b8
  Pain annotations below each stage (12px, #94a3b8, italic):
  [1] Word of mouth, no formal system
  [2] Verbal negotiation, daily renegotiation
  [3] Unknown pickup time, can't plan
  [4] Inconsistent — 30–90 min variance
  [5] Overcrowded vehicles, spoilage risk
  [6] Late arrival = lost prime placement

  Emotion curve: wavy line graph (SVG path) above AS-IS stages, dipping below baseline at stages 4–6

TO-BE ROW (bottom, label "With OneRoute"):
  Stage markers: filled circles, #4ade80
  Stage labels: 13px, #f8fafc
  Benefit annotations below each stage (12px, #4ade80):
  [1] App/WhatsApp subscription signup
  [2] One-time plan selection, auto-renews
  [3] Confirmed 4:45 AM EV departure
  [4] Fixed slot, zero negotiation
  [5] Dedicated cargo compartment, EV fleet
  [6] 5:15 AM guaranteed — market-ready

  Emotion curve: smooth rising arc through all stages, peaking at stage 6
```

### Visual Direction Notes
- AS-IS curve: dashed line, `#ef4444` (subtle red to signal pain), not aggressive
- TO-BE curve: smooth solid line, `#4ade80`
- Journey map frame: full-width dark panel, `#111318`, 24px border-radius, internal padding 48px
- Stage separators: `1px rgba(255,255,255,0.06)` vertical lines
- Section label badges: `[Before OneRoute]` / `[With OneRoute]` — pill tags in matching colors
- Keep annotations brief — 6–8 words per annotation maximum

---

## SLIDE 08 — Business Model

**Slide Title:** `Subscription Architecture`
**Previously:** "Business Model / Subscription Tiers"

### Layout Description
Three-tier pricing card layout. Centered on slide. Cards slightly elevated from base. Pro card is "featured" — taller, brighter border, slight scale-up.

```
[EYEBROW]: "Business Model"
[HEADING]: "Built for predictability on both sides"
[BODY]: "OneRoute's subscription model creates stable revenue for the platform
         and eliminates daily cost uncertainty for vendors. Three tiers address
         the full spectrum of Sector 24 vendor scale."

THREE PRICING CARDS (below heading):

  STARTER — ₹1,499/month
  Best for: Solo vendors, vegetable & flower stalls
  Includes:
  • 1 fixed daily pickup slot
  • Up to 80kg cargo capacity
  • Shared EV compartment
  • WhatsApp booking & support
  • 4.5 AM fixed departure, Alampur

  PRO — ₹3,299/month         [FEATURED — taller card, #4ade80 border]
  Best for: Dairy distributors, multi-stall operators
  Includes:
  Everything in Starter, plus:
  • 2 pickup slots (AM + mid-morning)
  • Up to 200kg cargo capacity
  • Priority loading sequence
  • Dedicated compartment section
  • Real-time WhatsApp ETA updates
  • Monthly invoice (GST-compliant)

  ENTERPRISE — ₹7,499/month
  Best for: Festival suppliers, mithai wholesalers
  Includes:
  Everything in Pro, plus:
  • Burst capacity on demand (festival surges)
  • 3 route slots, flexible timing
  • Dedicated account manager
  • Custom invoice cycle
  • Cold-chain priority routing
```

### Visual Direction Notes
- Starter/Enterprise cards: `#111318` bg, `1px rgba(255,255,255,0.08)` border, `20px` border-radius
- Pro card: `#111318` bg, `1.5px solid #4ade80` border (full perimeter), soft green glow — `0 0 40px rgba(74,222,128,0.12)`
- Pro card: show "Most Popular" tag top-center, `#4ade80` pill
- Price: JetBrains Mono 40px weight 300, `#f8fafc`
- Period: `/month` in 16px `#94a3b8` inline after price
- Feature list: `✓` in `#4ade80`, feature text in 14px `#94a3b8`

---

## SLIDE 09 — Cultural & Anthropological Context

**Slide Title:** `Cultural Context`
**Previously:** "Cultural Question" + "Anthropological Focus" + "Colour Culture"

### Layout Description
Three-part horizontal content flow. Left: the cultural question framing. Center: key anthropological insight. Right: a visual color culture analysis panel showing the semiotic significance of colors in Sector 24 market culture.

```
LEFT THIRD:
  EYEBROW: "Anthropological Frame"
  HEADING (32px): "Can infrastructure feel trustworthy to vendors who've never had it?"
  BODY (15px, #94a3b8):
  "Our research question wasn't logistical — it was social.
   Introducing formal, subscription-based logistics into a
   market culture built on verbal agreements, personal
   relationships, and daily cash transactions requires
   more than good UX. It requires institutional trust
   built incrementally."

CENTER THIRD:
  INSIGHT CALLOUT:
  "The Tempo Driver as Social Infrastructure"
  [Quote callout style]
  "The existing informal tempo driver isn't just a vehicle
   — he's a market social hub. He knows every vendor's
   stall, family, and preferred timing. OneRoute must
   replicate this social function, not just the logistics."

RIGHT THIRD:
  COLOR CULTURE PANEL:
  LABEL: "Semiotic Color Analysis · Sector 24"

  Color meaning strips (horizontal bars with labels):
  [SAFFRON/ORANGE] → Festival, auspicious goods, trust
  [GREEN] → Fresh produce, growth, permission
  [WHITE] → Dairy, purity, reliability
  [RED] → Urgency, discount signals, heat
  [GOLD/YELLOW] → Premium, sweetness, mithai category

  DESIGN IMPLICATION:
  "OneRoute's emerald-on-dark UI signals freshness and
   permission — green as 'go' is universal, but in
   Sector 24 it carries additional produce-category trust."
```

### Visual Direction Notes
- Three panels: subtle separator lines between, no card borders on this slide — open layout
- The color semiotic strips: actual colored bars (16px height, full panel width), label right-aligned
- Color strips should feel like a palette swatch row — refined, not a folk art chart
- Quote callout: apply the `3px #4ade80` left-border style
- This is an intellectual slide — the typography should feel considered and editorial

---

## SLIDE 10 — Cultural Mapping & Strategic Frame

**Slide Title:** `Strategic Positioning`
**Previously:** "Cultural Mapping" + "Core Strategy Thematic Analysis"

### Layout Description
Full-width positioning map (2×2 quadrant matrix) centered on slide. Four quadrant labels. OneRoute plotted with an accent dot. Competitor/alternative solutions plotted as muted dots. Below the map: three strategic themes as horizontal tag-with-description rows.

```
POSITIONING MAP (centered, 600×600px):

  Y-AXIS: "Service Reliability" (low → high, bottom → top)
  X-AXIS: "Vendor Cost" (high → low, left → right)

  QUADRANT LABELS (at corners, 13px, #475569):
  Top-left: "Premium & Reliable (but costly)"
  Top-right: "Ideal Zone — OneRoute Target"
  Bottom-left: "Expensive & Unreliable (avoid)"
  Bottom-right: "Cheap but Unreliable (status quo)"

  PLOTTED POINTS:
  • OneRoute: filled circle 16px, #4ade80, glow halo — positioned top-right
  • Informal tempos: muted circle 10px, #475569 — bottom-right (cheap, unreliable)
  • Formal courier (DTDC/Porter): muted circle 10px — top-left (reliable, expensive)
  • "Doing it yourself" / vendor-owned auto: muted — bottom-left

  AXIS LINES: 1px rgba(255,255,255,0.1), dashed

STRATEGIC THEMES ROW (below map, 3 items):

  [1] Fixed Routes as Trust Anchors
  "Predictable routes create vendor confidence.
   Fixed = promise. Promise = subscription."

  [2] Shared Fleet as Unit Economics Engine
  "Multi-vendor sharing on each route achieves
   sub-₹150/vendor/day cost floor — below solo alternatives."

  [3] EV Fleet as Brand Signal
  "Electric vehicles aren't just cost-efficient —
   they signal modernity to a market ready for formal infra."
```

### Visual Direction Notes
- Positioning map: dark panel `#111318`, `1px rgba(255,255,255,0.06)` border, `20px` border-radius, internal padding 48px
- Grid lines: subtle `rgba(255,255,255,0.04)` grid behind quadrant
- OneRoute dot: animate-implied glow (concentric rings `rgba(74,222,128,0.1)`)
- Strategic themes: each in its own mini card, `#111318` bg, left `2px #4ade80` border accent
- Theme number: `01 / 02 / 03` in JetBrains Mono 11px `#4ade80`

---

## SLIDE 11 — Design System

**Slide Title:** `Design System`
**Previously:** "Colour Culture" (repurposed into formal design system documentation)

### Layout Description
Structured design system showcase. Four horizontal bands: (1) Color Tokens, (2) Typography Scale, (3) Component Library Preview, (4) Icon System.

```
BAND 1 — Color Tokens:
  EYEBROW: "Design System · Color"
  Row of color chips (6 chips):
  [Canvas #0d0d0d] [Card #111318] [Elevated #1a1f2e] [Accent #4ade80] [Cyan #22d3ee] [Text #f8fafc]
  Each chip: 56×56px rounded square + hex label below + semantic name above

BAND 2 — Typography Scale:
  EYEBROW: "Design System · Type"
  Live type specimens:
  "Display" → "OneRoute" in 56px Inter 300
  "Heading" → "Subscription Tiers" in 32px Inter 400
  "Body" → "Route-based logistics for India's daily goods market." in 16px Inter 400
  "Caption" → "Sector 24 · Field Research 2024" in 12px Inter 400 #94a3b8
  "Mono" → "₹3,299 / month" in 24px JetBrains Mono 300

BAND 3 — Components:
  EYEBROW: "Design System · Components"
  Show 4 component previews at small scale:
  [Stat Card] [Persona Card] [Tier Card] [Journey Stage Marker]
  Each labeled with component name below

BAND 4 — Spacing / Grid:
  EYEBROW: "Design System · Spacing"
  Visual scale blocks showing 8pt grid (8 / 16 / 24 / 32 / 48 / 64 / 80px)
  Each block: labeled with value, width proportional to value
```

### Visual Direction Notes
- This is a meta-slide about the design system itself — should feel like a Figma component page
- Dark, structured, minimal — this is the most technical slide
- Color chips: `4px` border-radius, bordered with `1px rgba(255,255,255,0.1)`
- Typography specimens: left-aligned, no decorative containers
- Component previews: tiny but accurate — scale down the actual components, don't sketch approximations
- White space: generous. Do not pack all 4 bands tightly.

---

## SLIDE 12 — Information Architecture

**Slide Title:** `App Information Architecture`
**Purpose:** Show the logical structure of the OneRoute vendor app

### Layout Description
Tree/sitemap diagram, centered on dark background. Root node → 4 primary sections → child nodes. Clean node-and-line diagram style.

```
ROOT NODE:
  "OneRoute App"
  (pill, #4ade80 bg, #0d0d0d text, 14px Inter 600)

4 PRIMARY BRANCHES:
  [Home Dashboard] → [My Routes] → [Cargo Booking] → [Account]

CHILD NODES per branch:

  Home Dashboard:
    • Morning Status (ETA, today's slot)
    • Notifications
    • Quick Actions

  My Routes:
    • Active Subscription
    • Route Map (Alampur → Sector 24)
    • Schedule Calendar

  Cargo Booking:
    • Book a Slot
    • Declare Cargo Type & Weight
    • Special Instructions
    • Booking Confirmation

  Account:
    • Subscription Plan
    • Payment History
    • Invoices (GST)
    • Support (WhatsApp)

FOOTER NOTE:
  "Architecture prioritises the vendor's morning workflow —
   the app should answer 'Where is my vehicle?' before anything else."
```

### Visual Direction Notes
- Nodes: rounded rectangles, `#111318` bg, `1px rgba(255,255,255,0.08)` border, `12px` border-radius, 14px Inter 400 text
- Root node: `#4ade80` bg, `#0d0d0d` text
- Level 2 nodes (branches): `1px #4ade80` border, `#0d0d0d` bg
- Level 3 nodes: standard node style
- Connecting lines: `1.5px`, `rgba(74,222,128,0.3)`, right-angled paths (not curved)
- Background: pure `#0d0d0d`, no card container around the diagram
- Diagram width: use full 1200px content width

---

## SLIDE 13 — UI Screens: Home & Dashboard

**Slide Title:** `UI Design · Dashboard`
**Purpose:** Show the primary vendor-facing app screen

### Layout Description
Three phone mockups centered on slide, slightly cascaded (center phone largest/closest, flanking phones offset-y). Deep gradient background with green glow halo behind center phone.

```
BACKGROUND:
  radial-gradient from center: rgba(74,222,128,0.12) → #0d0d0d

CENTER PHONE (primary, 320px wide rendered):
  Screen: Home Dashboard
  Content:
    - Header: "Good morning, Ramesh" / "Today's route: 4:45 AM"
    - Status card: GREEN "Your slot is confirmed" / ETA: 4:45 AM, Alampur Gate
    - Route progress: Alampur ●——————○ Sector 24
    - Cargo summary: "Vegetables · 68kg · Compartment B"
    - Next pickup: tomorrow's slot info
    - Bottom nav: Home / Routes / Booking / Account

LEFT PHONE (secondary, offset -120px Y, slightly blurred/smaller):
  Screen: Route Map view
  Map showing Alampur → Sector 24 route with EV icon animated-implied

RIGHT PHONE (secondary, offset -80px Y, slightly blurred/smaller):
  Screen: Booking screen (Cargo declaration)
  Form: Cargo type selector / Weight input / Special instructions / Confirm button

BELOW PHONES:
  [Caption row]
  "Home Dashboard" / "Live Route View" / "Cargo Booking"
  (13px, Inter 500, #94a3b8)
```

### Visual Direction Notes
- Phone frame: iPhone 15 Pro style, `#1c1c1e` titanium, `47px` border-radius
- Center phone drop shadow: `0 80px 160px rgba(0,0,0,0.8)`, `0 0 0 1px rgba(255,255,255,0.08)`
- Glow halo: ellipse behind center phone, `rgba(74,222,128,0.15)` → transparent, ~400px blur radius
- Screen content: dark UI (`#0d0d0d` bg), green accent (`#4ade80`) for confirmed states
- Left/right phones: `opacity: 0.7`, `scale: 0.88`, shadow-less or reduced shadow
- No tilt/rotation — Athlevo style is dead-straight, no perspective transforms

---

## SLIDE 14 — UI Screens: Onboarding & Subscription

**Slide Title:** `UI Design · Onboarding`
**Purpose:** Show the subscription signup and plan selection flow

### Layout Description
5 phone screens in a single horizontal strip, evenly spaced. Each screen is a step in the onboarding flow. Background dark. Small step indicator dots below phones.

```
PHONE STRIP (5 phones, equal size, ~220px wide each):

  Screen 1: Welcome
  "Welcome to OneRoute"
  [OneRoute logo mark]
  "Reliable. Fixed. Yours."
  [Get Started button — #4ade80 bg, #0d0d0d text]

  Screen 2: Market Selection
  "Which market do you serve?"
  [Sector 24 Ludhiana — radio selected]
  [Other markets — coming soon]

  Screen 3: Plan Selection
  Tier cards (compact):
  Starter ₹1,499 / Pro ₹3,299 (highlighted) / Enterprise ₹7,499

  Screen 4: Cargo Profile
  "Tell us about your goods"
  [Vegetables / Dairy / Sweets / Flowers / Other]
  Weight range slider

  Screen 5: Confirmation
  "You're all set, Priya"
  First pickup: Tomorrow, 4:45 AM
  [Invite a neighbour vendor] (viral loop prompt)

STEP INDICATORS (below strip):
  ●—●—●—●—●
  (filled #4ade80, connecting line rgba(255,255,255,0.1))
```

### Visual Direction Notes
- All 5 phones at equal size, equal y-position — clean strip, not cascaded
- Phone size: ~220px wide rendered on slide
- Strip spacing: 24px gap between phones
- Slight drop shadow on each: `0 20px 60px rgba(0,0,0,0.5)`
- Glow behind strip: very subtle, `rgba(74,222,128,0.06)`, full-width ellipse
- Screen labels below each phone (13px `#94a3b8`): "Welcome", "Market", "Plan", "Profile", "Confirm"

---

## SLIDE 15 — Fleet Strategy

**Slide Title:** `Fleet Strategy`
**Previously:** "Fleet Strategy"

### Layout Description
Split slide. Left: fleet strategy narrative + vehicle specs. Right: top-down illustrative vehicle route diagram (abstract, not photographic) showing fleet deployment across the Alampur–Sector 24 corridor.

```
LEFT PANEL (45%):
  EYEBROW: "Fleet Infrastructure"
  HEADING: "Purpose-built EV fleet for fixed-route, high-frequency logistics"

  FLEET SPECS TABLE:
  Vehicle Type: Mahindra Treo Zor (EV)
  Cargo Capacity: 550 kg per vehicle
  Range: 140 km per charge
  Route Length: Alampur → Sector 24 (22 km)
  Daily Trips: 2 per vehicle (AM + mid-morning)
  Fleet Size (Phase 1): 4 vehicles
  Fleet Size (Full): 12 vehicles (by month 18)

  CARGO COMPARTMENT SYSTEM:
  Each vehicle: 4 labelled compartments
  Compartment A: Dairy (cold-safe)
  Compartment B: Produce (ventilated)
  Compartment C: Dry goods / Mithai
  Compartment D: Overflow / Flex

RIGHT PANEL (55%):
  ROUTE DIAGRAM (abstract):
  Minimalist top-down route map:
  - Alampur origin marker (● #4ade80, label)
  - Sector 24 destination marker (● #4ade80, label)
  - Route path: single curved line, dashed
  - 3 intermediate pickup nodes along route
  - EV vehicle icon on route (position indicator)
  - Distance label: "22 km / ~35 min"
```

### Visual Direction Notes
- Route diagram: dark bg, abstract — NOT a real Google Maps screenshot
- Line style: `2px` dashed, `#4ade80`, gentle curve
- Nodes: 12px filled circles, `#4ade80`
- Origin/destination: 20px filled circle + label pill
- EV icon: simple flat 2-stroke vector icon, `#4ade80`, positioned mid-route
- Fleet specs: small data table, `#111318` rows alternating with `rgba(255,255,255,0.02)`, mono font for values
- Keep left panel clean — no crowding

---

## SLIDE 16 — Testing & Iteration Strategy

**Slide Title:** `Testing & Iteration Strategy`
**Previously:** "90-Day Validation Plan"

### Layout Description
Horizontal 3-phase timeline. Each phase is a card. Below timeline: key success metrics in a 4-column stat row.

```
PHASE TIMELINE (3 cards, horizontal):

  PHASE 01 — Days 1–30: "Pilot Launch"
  Status indicator: #4ade80 (active/live)
  Focus: Trust & Operations
  Objective: Sign 12 founding vendors. Run daily route with 2 EVs.
  Test: Will vendors pay ₹1,499/month for a fixed slot they can't see yet?
  Key activity: WhatsApp-first onboarding, daily check-in calls
  Metric: NPS, churn rate, slot adherence rate

  PHASE 02 — Days 31–60: "Feedback & Refinement"
  Status indicator: #475569 (upcoming)
  Focus: Product & UX
  Objective: Ship app v0.1. Migrate WhatsApp ops to in-app booking.
  Test: Do vendors use the app or revert to WhatsApp?
  Key activity: Weekly usability sessions, cargo tracking beta
  Metric: App DAU, booking completion rate, support ticket volume

  PHASE 03 — Days 61–90: "Scale Decision"
  Status indicator: #475569 (upcoming)
  Focus: Unit Economics
  Objective: Reach 28 vendors. Model fleet expansion economics.
  Test: Is ₹3,299 Pro tier viable at current COGS?
  Key activity: Financial model stress test, investor briefing prep
  Metric: Contribution margin, CLV, fleet utilisation rate

SUCCESS METRICS ROW (below phases):
  [Target NPS: 72+] [Slot Adherence: 94%] [Month-3 Churn: <8%] [Vendor Referral Rate: 35%]
  (4 stat cards, JetBrains Mono, compact height)
```

### Visual Direction Notes
- Phase cards: equal width, `#111318` bg, `1px rgba(255,255,255,0.08)` border, `20px` border-radius, `32px` padding
- Active phase (Phase 01): `1px #4ade80` border, subtle left glow
- Phase number: JetBrains Mono 11px `#4ade80`, letter-spacing 0.1em
- Phase timeline connector: `1.5px` horizontal dashed line between cards, `rgba(255,255,255,0.1)`
- Status dot: 8px circle, `#4ade80` (active) or `#475569` (upcoming)
- Metric cards below: very compact, top-accent-bar style, half the height of phase cards

---

## SLIDE 17 — Outcomes & Reflection

**Slide Title:** `Outcomes & Reflection`
**Purpose:** Close the case study — what was learned, what's next

### Layout Description
Closing hero slide. Two-part structure: top half = quantified outcomes in large stat display. Bottom half = designer's reflection / closing statement. Minimal, editorial, emotionally resonant.

```
TOP HALF — Outcomes:
  EYEBROW: "Projected Outcomes · 90-Day Pilot"

  STAT ROW (4 large stats):
  "28" / "Vendors at pilot scale"
  "₹82K" / "Monthly recurring revenue at Day 90"
  "94%" / "Route slot adherence target"
  "4 EVs" / "Fleet size, Phase 1"

  [Thin gradient divider]

BOTTOM HALF — Reflection:
  HEADING (40px, weight 300):
  "Infrastructure isn't built overnight.
   Trust is built in days."

  BODY (18px, weight 400, #94a3b8, max 700px, centered):
  "OneRoute's design challenge was never purely logistical.
   The platform needed to earn trust from vendors whose
   livelihoods depend on reliability — vendors who had been
   let down by informality for decades. The design system,
   the subscription model, and the EV fleet are all in service
   of a single goal: becoming the most reliable thing in a
   vendor's morning."

  CLOSING TAGS (centered):
  [Strategy] [UX Research] [Service Design] [Business Model] [Figma]

  FINAL LINE (13px, #475569, centered):
  "OneRoute · A Route-Based Goods Mobility Platform · India · 2024"
  "Designed by [Your Name] · Case Study Presentation"
```

### Visual Direction Notes
- Stat numbers: JetBrains Mono 64px, weight 300, `#f8fafc` — feel monumental
- Stat labels: 14px Inter 500, `#94a3b8`
- Heading: center-aligned, Inter Light 300, 40px — elegiac, not triumphant
- The word "Trust" in the heading: `#4ade80` accent color
- Closing tags: pill style, `rgba(74,222,128,0.08)` bg, `rgba(74,222,128,0.3)` border, `#86efac` text
- Background: return to the hero radial glow — green emanation top-center, `#0d0d0d` field
- Bottom-right: very small OneRoute wordmark, `#475569`

---

## Slide Order Summary

| # | Slide Title | Type | Key Element |
|---|---|---|---|
| 01 | Hero / Cover | Title Slide | Wordmark + radial glow |
| 02 | Project Overview | Overview | Stats grid + narrative |
| 03 | Problem Statement | Problem | Display quote + 3 pillars |
| 04 | Research Approach | Research | Photo + methodology |
| 05 | Ethnographic Findings | Research | 6 insight cards + quote |
| 06 | User Archetypes | Personas | 3 persona cards |
| 07 | Vendor Journey Map | Journey | AS-IS vs TO-BE timeline |
| 08 | Subscription Architecture | Business Model | 3 pricing cards |
| 09 | Cultural Context | Strategy | 3-panel cultural analysis |
| 10 | Strategic Positioning | Strategy | Positioning map + themes |
| 11 | Design System | System | Color + type + components |
| 12 | App Information Architecture | IA | Sitemap tree |
| 13 | UI Design · Dashboard | UI Screens | 3 phone cascade |
| 14 | UI Design · Onboarding | UI Screens | 5-phone strip |
| 15 | Fleet Strategy | Solution | Route diagram + specs |
| 16 | Testing & Iteration Strategy | Process | 3-phase timeline |
| 17 | Outcomes & Reflection | Closing | Stats + closing narrative |

---

*This document, combined with `DESIGN.md` and `preview.html`, constitutes the complete Figma execution brief for the OneRoute case study redesign.*
