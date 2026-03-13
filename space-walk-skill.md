# Space Walk Design System — Agent Specification

> Load this file in Claude Code, Cursor, or GitHub Copilot to give your coding agent full context on the Space Walk design system.

---

## 1. Philosophy

Space Walk is a **neumorphic space-tech design system** for SaaS productivity dashboards. Every surface floats. Every interaction glows.

**Core principles:**
- **Neumorphic depth** — all surfaces are extruded from the background using dual-direction box shadows (light top-left, dark bottom-right). Nothing is flat; nothing is floating in a void.
- **Neon accent economy** — `#00C8FF` (neon cyan) is the *only* accent color. It appears sparingly: active states, primary actions, glow effects, stat values. Overusing it dilutes the effect.
- **Dark core, light shell** — the background is pearl white (`#EAEAF0`), but deep navy (`#1A1A2E`) surfaces appear for high-emphasis elements (active sidebar links, dark cards, toasts). This contrast creates visual hierarchy without changing the light theme.
- **Pill-first radius** — prefer `--radius-full` (999px) for interactive elements, `--radius-2xl` (32px) for cards, `--radius-xl` (24px) for inputs. Sharp corners are never used.
- **Airy spacing** — use `--space-8` (2rem) as the default padding unit for cards and panels. Tight UI feels cheap.

**What Space Walk is NOT:**
- It is not glassmorphism (no background-blur on cards)
- It is not flat design (every surface must have neumorphic shadow)
- It is not dark mode by default (the primary theme is light pearl)

---

## 2. Design Tokens

Link: `<link rel="stylesheet" href="space-walk.css">`

### Color Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary` | `#00C8FF` | CTA buttons, active states, glow accents |
| `--color-primary-hover` | `#00AADD` | Hover state for primary |
| `--color-primary-subtle` | `rgba(0,200,255,0.1)` | Hover fills, selected rows |
| `--color-primary-glow` | `rgba(0,200,255,0.35)` | Box-shadow glow |
| `--color-secondary` | `#1A1A2E` | Dark surfaces, active nav, toasts |
| `--color-accent` | `#7C5CFC` | Accent badges, secondary highlights |
| `--color-bg` | `#EAEAF0` | Page background |
| `--color-surface` | `#EAEAF0` | Card/panel background |
| `--color-surface-raised` | `#F4F4F8` | Dropdowns, modals |
| `--color-surface-sunken` | `#D8D8E2` | Inputs, code blocks |
| `--color-border` | `#D0D0DC` | Visible borders |
| `--color-border-subtle` | `#E2E2EA` | Dividers |
| `--color-text` | `#1A1A2E` | Primary text |
| `--color-text-muted` | `#6B6B8A` | Secondary text, labels |
| `--color-success` | `#00D48A` | Success states |
| `--color-warning` | `#FFB020` | Warning states |
| `--color-error` | `#FF4D6A` | Error states |

### Typography

| Token | Value |
|-------|-------|
| `--font-display` | `'Space Grotesk', 'Inter', system-ui` |
| `--font-body` | `'Inter', 'DM Sans', system-ui` |
| `--font-mono` | `'JetBrains Mono', 'Fira Code', monospace` |

Add to `<head>`:
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

### Shadows (Neumorphic)

| Token | Usage |
|-------|-------|
| `--shadow-neu-sm` | Small extruded elements (badges, small buttons) |
| `--shadow-neu` | Standard cards, default buttons |
| `--shadow-neu-lg` | Hover state elevation, sidebars |
| `--shadow-neu-inset` | Active/pressed state, form inputs |
| `--shadow-glow` | Focus ring with neon glow |
| `--shadow-glow-sm` | Subtle glow on small elements |
| `--shadow-dark` | Dark surface shadows |

### Spacing Scale

`4px` base unit. Tokens: `--space-1` (4px) through `--space-20` (80px).

### Border Radius

`--radius-sm` (6px) → `--radius-md` (12px) → `--radius-lg` (18px) → `--radius-xl` (24px) → `--radius-2xl` (32px) → `--radius-full` (9999px)

---

## 3. Component Specifications

### Buttons
- Default: neumorphic extruded surface, pill shape
- `.btn.primary`: neon cyan fill + glow shadow. Use for ONE primary action per screen.
- `.btn.secondary`: transparent + cyan border + glow. Use for secondary CTAs.
- `.btn.ghost`: no background, no shadow. Use for tertiary/text actions.
- `.btn.dark`: deep navy fill + cyan text. Use on dark surfaces.
- Never use more than 2 button variants in the same control group.
- Always pair `.btn.primary` with `.btn.ghost` or `.btn.secondary`, never two primaries.

### Cards
- All cards use `border-radius: var(--radius-2xl)` and `box-shadow: var(--shadow-neu)`.
- `.card` — general container. Default padding `--space-8`.
- `.stat-card` — KPI display. Always includes: `.stat-label`, `.stat-value`, optionally `.stat-change`.
- `.card.dark-card` — deep navy surface for emphasis or dark widgets.
- `.card.glow` — primary action card with cyan border glow.
- Cards MUST have a white-ish border: `border: 1px solid rgba(255,255,255,0.6)` for the neumorphic light-catch effect.

### Form Inputs
- All inputs use neumorphic inset shadow by default.
- Focus state: cyan border + subtle glow ring.
- Always wrap inputs in `.field` with a `<label>` and optional `.hint` / `.error-msg`.
- Toggle switches replace checkboxes for binary settings.

### Navigation
- `.sidebar` is the primary nav pattern for dashboards.
- Active sidebar links: dark navy background + cyan text — never just underline.
- `.sidebar-link.active` creates the "floating" pill effect that matches the screenshot's depth style.
- `.navbar` is for marketing/content pages.

### Badges
- Use sparingly — max 1 badge per table row, max 2 per card.
- `.badge.primary` with cyan glow for "live" / "active" status.
- `.badge.dark` for secondary status on light cards.

### Tables
- Always wrap in `.table-wrapper` for neumorphic card container.
- Use `.badge` for status cells, `.text-muted` for secondary columns.
- Sortable headers use `.sortable` class, active sort uses `.sorted`.

### Stat Cards
- The `.stat-value.accent` class applies the neon cyan glow to numbers — use for the most important metric on a screen only.
- Always show trend via `.stat-change.up` (green) or `.stat-change.down` (red).

### Modals
- Overlay uses `backdrop-filter: blur(6px)` for depth.
- Modal body uses `--shadow-neu-lg` — extruded from the blurred background.
- Always include `.modal-close` button in header.

### Avatars
- Default: dark navy background + cyan initials.
- `.avatar.glow` for user profile highlights.
- Use `.avatar-group` for team member lists — overlap with `margin-left: -10px`.

---

## 4. Layout System

### Page Shell Pattern (dashboard)
```html
<div class="page-shell">
  <aside class="sidebar">...</aside>
  <main class="page-content">
    <header class="page-header">...</header>
    <!-- content -->
  </main>
</div>
```

### Grid System
- `.grid-2`, `.grid-3`, `.grid-4` — fixed column grids, `gap: --space-6`
- `.grid-auto` — auto-fit responsive grid, min 240px columns
- All grids collapse to single column at `768px`

### Spacing Rhythm
- Section gap: `--space-8` (2rem)
- Card internal padding: `--space-8` (2rem)
- Between cards: `--space-6` (1.5rem)
- Inline elements: `--space-3` (0.75rem)

---

## 5. Page Templates

### Dashboard (`space-walk-sample-dashboard.html`)
- Full page-shell with sidebar
- 4 stat cards (grid-4)
- Line chart area
- Recent activity table
- Sidebar has: logo, section labels, nav links with icons, user avatar at bottom

### Home / Marketing (`space-walk-sample-home.html`)
- Centered hero with H1 + primary + secondary CTAs
- Feature grid (3-up cards)
- Pricing section
- Footer

### CRUD / Data Table (`space-walk-sample-crud.html`)
- Navbar + breadcrumb
- Filters toolbar (search input + badges)
- Full data table with sort, badges, pagination
- Modal for create/edit

### Auth (`space-walk-sample-auth.html`)
- Centered single card
- Login + register toggle tabs
- Form fields + toggle + primary CTA
- Dark card variant for premium feel

### Product Info (`space-walk-sample-product.html`)
- Horizontal layout: media + details
- Stat cards for key metrics
- Tab panel for details/specs/reviews

### Multi-step Form (`space-walk-sample-form.html`)
- Progress indicator (stepper)
- Step-by-step field groups
- Navigation buttons (back/next)
- Summary step before submit

---

## 6. Code Standards

### HTML patterns
```html
<!-- Card -->
<div class="card">
  <div class="card-header">
    <span class="card-title">Title</span>
    <span class="badge primary">Live</span>
  </div>
  <div class="card-body">Content</div>
</div>

<!-- Stat card -->
<div class="stat-card">
  <div class="stat-icon">📊</div>
  <span class="stat-label">Total Users</span>
  <span class="stat-value accent">48,291</span>
  <span class="stat-change up">↑ 12.4%</span>
</div>

<!-- Button group -->
<div class="cluster">
  <button class="btn primary">Save changes</button>
  <button class="btn ghost">Cancel</button>
</div>
```

### Dark mode
Add `class="dark"` to `<body>` to activate dark mode tokens. All components respect dark mode via `body.dark` cascade.

### Google Fonts
Always include this in `<head>` before the stylesheet:
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

---

## 7. Anti-Patterns

❌ **Don't remove neumorphic shadows** — flat cards break the entire visual language.
❌ **Don't use the accent color for body text** — cyan is for UI chrome only.
❌ **Don't use sharp corners** — every interactive element needs at least `--radius-xl`.
❌ **Don't stack two `.btn.primary`** — dilutes the CTA hierarchy.
❌ **Don't use more than 3 badge types per page** — visual noise.
❌ **Don't use white as a card background** — it destroys the neumorphic light-catch; use `--color-surface` (`#EAEAF0`).
❌ **Don't omit `border: 1px solid rgba(255,255,255,0.6)` on cards** — the light-edge is essential for depth.
❌ **Don't add backdrop-filter to cards** — that's glassmorphism, not neumorphism.
❌ **Don't use gradients** — Space Walk avoids gradients entirely; depth comes from shadows, not fills.
