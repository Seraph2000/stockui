# StockUI - Concept Document

## Vision

**GUI Engineering**: A paradigm shift from "building UIs" to "instructing UIs to build themselves."

Like CSS is to HTML, StockUI is to layouts - a declarative layer that handles structure so you focus on content.

---

## The Problem

1. **Repetitive layout work** - Every project: set up grid, breakpoints, spacing, nav patterns
2. **Inconsistency creep** - Styles drift across pages/products
3. **Responsive is hard** - Mobile-first sounds good, implementation is tedious
4. **Design-dev gap** - Designers think in rules, devs implement in pixels

## The Solution

**Rule-based self-structuring UI**

Instead of:
```css
.container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }
.card { display: flex; flex-direction: column; ... }
@media (max-width: 768px) { .grid { grid-template-columns: 1fr; } }
/* ...hundreds more lines */
```

Write:
```yaml
layout:
  contain: 1200px, centered
  padding: comfortable

components:
  card: flex-column, rounded, shadowed

responsive:
  mobile: single-column, stacked
```

StockUI generates the CSS, components, and responsive behavior.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Rule Definition                   │
│  (YAML/JSON/Natural Language)                       │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│                   StockUI Engine                     │
│  - Parser (rules → AST)                             │
│  - Resolver (defaults, inheritance, conflicts)       │
│  - Generator (AST → output)                         │
└─────────────────────┬───────────────────────────────┘
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
     ┌─────────┐ ┌─────────┐ ┌─────────┐
     │   CSS   │ │  React  │ │  Vue    │
     │ Output  │ │ Comps   │ │ Comps   │
     └─────────┘ └─────────┘ └─────────┘
```

---

## Rule Categories

### 1. Theme
```yaml
theme:
  mode: dark | light | auto
  colors:
    background: "#080130"
    foreground: "#edeae1"
    primary: "#2463d1"
    accent: "#f08dd2"
    error: "#ff4444"
    success: "#44ff44"
  fonts:
    heading: "Patua One"
    body: "Roboto"
    mono: "Roboto Mono"
```

### 2. Layout
```yaml
layout:
  max-width: 1200px
  alignment: left | center | right
  spacing:
    unit: 8px
    scale: [0, 1, 2, 4, 8, 16]  # multipliers
  container:
    padding: 2  # 2 * 8px = 16px
```

### 3. Components
```yaml
components:
  card:
    display: flex-column
    corners: rounded-md
    shadow: subtle
    padding: 3
  button:
    corners: rounded-sm
    states: [hover-lift, active-press]
  input:
    border: thin
    focus: glow-primary
```

### 4. Responsive
```yaml
responsive:
  breakpoints:
    mobile: 0-767px
    tablet: 768-1023px
    desktop: 1024px+
  behaviors:
    mobile:
      nav: hamburger
      grid: single-column
      cards: full-width
    tablet:
      grid: 2-column
    desktop:
      grid: auto-fit, min 300px
```

### 5. Content-Aware
```yaml
content:
  lists:
    few: < 5 items → simple list
    medium: 5-20 items → grid
    many: > 20 items → paginated grid
  images:
    hero: full-width, 16:9
    thumbnail: square, lazy-load
```

---

## Implementation Phases

### Phase 1: CSS Generator (MVP)
- Parse YAML rules
- Output vanilla CSS
- Support theme + layout + responsive

### Phase 2: Component Library
- Pre-built components that consume rules
- Framework-agnostic (web components?)
- Or adapters: React, Vue, Svelte

### Phase 3: AI Layer
- Natural language → rules
- "Make it dark with blue accents, cards for people, mobile-friendly"
- → generates YAML → generates CSS

### Phase 4: Visual Editor
- Drag-drop rule builder
- Live preview
- Export YAML/CSS

---

## Differentiation

| Existing Tools | StockUI |
|----------------|---------|
| Tailwind | Utility classes - you still arrange them | Rules → auto-arrangement |
| Bootstrap | Pre-built components - limited customization | Rules define components |
| CSS-in-JS | Programmatic but verbose | Declarative and concise |
| Figma | Design tool, not code | Generates real code |

---

## First Implementation: TalentBlender

Rules for TalentBlender:
```yaml
theme:
  mode: dark
  colors:
    background: "#080130"
    foreground: "#edeae1"
    primary: "#2463d1"
    accent: "#f08dd2"
    palette: [yellow, pink, teal, coral]  # signature feature

layout:
  max-width: 1200px
  alignment: left
  padding: comfortable

components:
  talent-card: flex-column, rounded, shadowed
  skill-tag: pill, primary-bg
  form: boxed, dark-inputs

responsive:
  mobile: stack, hamburger-nav
  desktop: sidebar-nav, grid-gallery

content:
  gallery:
    few: list-view
    many: card-grid, 3-column
```

---

## Open Questions

1. **Build-time vs runtime?** Generate CSS at build, or interpret rules in browser?
2. **How much magic?** More inference = easier but less control
3. **Escape hatches?** How to override when rules aren't enough?
4. **Versioning?** How to handle rule schema changes?

---

*Created: 2026-02-02*
*Status: Concept*
