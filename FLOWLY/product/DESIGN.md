---
name: Kinetic Clarity
colors:
  surface: '#faf8ff'
  surface-dim: '#d2d9f4'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#eaedff'
  surface-container-high: '#e2e7ff'
  surface-container-highest: '#dae2fd'
  on-surface: '#131b2e'
  on-surface-variant: '#464554'
  inverse-surface: '#283044'
  inverse-on-surface: '#eef0ff'
  outline: '#767586'
  outline-variant: '#c7c4d7'
  surface-tint: '#494bd6'
  primary: '#4648d4'
  on-primary: '#ffffff'
  primary-container: '#6063ee'
  on-primary-container: '#fffbff'
  inverse-primary: '#c0c1ff'
  secondary: '#4b41e1'
  on-secondary: '#ffffff'
  secondary-container: '#645efb'
  on-secondary-container: '#fffbff'
  tertiary: '#545c70'
  on-tertiary: '#ffffff'
  tertiary-container: '#6d7489'
  on-tertiary-container: '#fefcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#e2dfff'
  secondary-fixed-dim: '#c3c0ff'
  on-secondary-fixed: '#0f0069'
  on-secondary-fixed-variant: '#3323cc'
  tertiary-fixed: '#dbe2fa'
  tertiary-fixed-dim: '#bfc6dd'
  on-tertiary-fixed: '#141b2c'
  on-tertiary-fixed-variant: '#3f4759'
  background: '#faf8ff'
  on-background: '#131b2e'
  surface-variant: '#dae2fd'
typography:
  display:
    fontFamily: Plus Jakarta Sans
    fontSize: 44px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
    letterSpacing: -0.01em
  title-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: -0.005em
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
    letterSpacing: -0.005em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-md:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.04em
  caption:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '400'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-sm: 1rem
  margin: 2rem
  margin-sm: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style

This design system embodies high-velocity execution, intellectual calm, and structural precision. Engineered for modern high-performance teams, it replaces chaotic project clutter with airy, structured elegance. The aesthetic merges contemporary SaaS minimalism with tactile polish—combining disciplined whitespace, purposeful violet energy vectors, and structural hairline borders.

### Personality & Values
- **Decisive & Focused:** Uncluttered layouts prioritize cognitive ease. Key interactive moments surface organically without overwhelming user focus.
- **Architectural Polish:** Subtle 1px framing, low-contrast neutral layering, and balanced metric typography convey reliability and refined craft.
- **Electric Momentum:** Deep slate structures are enlivened by vibrant violet accents that direct operational momentum and celebrate task resolution.

### Design Direction
A refined blend of **Modern SaaS Functionalism** and **Subtle Layered Realism**. Surfaces rely on neutral zinc/slate grounding, hairline perimeter definition, and gentle atmospheric elevation rather than heavy skeumorphism or abrasive flat planes.

## Colors

The palette establishes an ordered visual hierarchy via crisp slate neutrals balanced by energetic, high-conversion indigo/violet focal points.

### Palette Architecture
- **Primary Canvas (`#F8FAFC` & `#FFFFFF`):** High-key, clean base backgrounds that maximize legibility and screen breathing room. Secondary surfaces shift to `#F1F5F9` for clear navigation rails and structural backdrops.
- **Primary & Interactive Accents (`#6366F1` & `#4F46E5`):** The core active driver. Applied deliberately to main CTAs, active segmented states, focus indicators, and key metric visualizations.
- **Lavender Tonal Containers (`#EEF2FF`, `#E0E7FF`):** Soft, non-fatiguing fills used for active pill tags, subtle state highlights, and tertiary button fills.
- **Deep Slate Hierarchy:**
  - `slate-900` (`#0F172A`): Primary headings, heavy values, and high-impact microcopy.
  - `slate-700` (`#334155`): Standard body typography and primary iconography.
  - `slate-500` (`#64748B`): Secondary supporting metadata, timestamps, and input placeholders.
- **Hairline Definition (`#E2E8F0`):** Neutral divider and perimeter tone maintaining clean visual containment without harsh boundaries.

## Typography

The typography system pairs **Plus Jakarta Sans** for expressive, human-centric geometry in display and headings with **Inter** for neutral, utilitarian micro-legibility in dense workflows, tables, and dashboards.

### Type Rules
- **Numerical & Data Density:** All numerical readouts, metric panels, and operational tables enforce tabular figures (`font-variant-numeric: tabular-nums`) to preserve columnar tracking.
- **Hierarchy Rhythm:** Page headings utilize bold negative tracking (`-0.02em`) to bind headline phrases into single visual landmarks.
- **Metadata Labels:** `label-sm` leverages uppercase or slight letter-spacing (`0.04em`) when applied within status pills and table headers for immediate scanning speed.

## Layout & Spacing

The structural layout utilizes a fluid 12-column grid anchored by responsive outer boundaries and consistent vertical increments based on an 8px grid baseline (with 4px micro-steps).

### Breakpoints & Adaptive Logic
- **Desktop (≥ 1280px):** 12-column grid, `margin: 2rem`, `gutter: 1.5rem`. Side-nav collapses to persistent vertical icon/label rail (240px wide). Main content spans maximum `1440px`.
- **Tablet (768px – 1279px):** 8-column layout, `margin: 1.5rem`, `gutter: 1rem`. Sidebar transitions into a drawer or 64px compact icon rail. Multi-column task boards switch to horizontal snap-scroll panels.
- **Mobile (< 768px):** 4-column layout, `margin: 1rem`, `gutter-sm: 1rem`. Views collapse to single-column card flows with persistent bottom-pinned action bars.

### Layout Spacing Directives
- **Component Interiors:** Compact cards and data cells utilize `space-sm` (8px) and `space-md` (16px) internal paddings. Large summary canvases and workspace cards implement `space-lg` (24px) padding.
- **Section Grouping:** Related inputs and metadata clusters maintain `space-sm` (8px) gaps. Unrelated functional panels maintain `space-xl` (32px) margins to preserve scan boundaries.

## Elevation & Depth

Visual depth is achieved through an interplay of hairline borders (`#E2E8F0`) and diffused, ambient lighting rather than heavy drop shadows. Surfaces appear slightly lifted above the `#F8FAFC` foundation.

### Elevation Hierarchy
- **Level 0 (Foundation):** `#F8FAFC` background. Completely flat with no shadow. Houses structural frames, secondary gutters, and kanban lane wells (`#F1F5F9`).
- **Level 1 (Surface Cards & Panels):** Solid `#FFFFFF` surface enclosed by a 1px solid `#E2E8F0` hairline border. Supported by a dual-stage diffused shadow: `0 1px 3px rgba(15, 23, 42, 0.04), 0 1px 2px rgba(15, 23, 42, 0.02)`.
- **Level 2 (Hovered Cards & Context Controls):** Lifted state for draggable task cards and interactive dashboard widgets: `0 4px 12px -2px rgba(15, 23, 42, 0.06), 0 2px 6px -1px rgba(15, 23, 42, 0.03)`, border subtly shifts to `#CBD5E1`.
- **Level 3 (Dropdown Menus & Popovers):** Higher elevation overlay: `0 10px 25px -5px rgba(15, 23, 42, 0.08), 0 8px 10px -6px rgba(15, 23, 42, 0.04)`.
- **Level 4 (Modals & Command Palettes):** Top-tier focal center: `0 20px 35px -10px rgba(15, 23, 42, 0.12), 0 10px 15px -5px rgba(15, 23, 42, 0.04)` over a backdrop blur of `backdrop-filter: blur(4px); background-color: rgba(15, 23, 42, 0.3)`.

## Shapes

The geometric architecture balances structured enterprise reliability with contemporary software friendliness. It adheres to an intentional distinction between containers and metadata tags.

### Radius System
- **Default Structural Containers (`rounded-md` / 0.5rem):** Form inputs, standard buttons, data table cells, and context menus.
- **Cards & Larger Surfaces (`rounded-lg` / 1rem):** Dashboard cards, modal panels, Kanban columns, and slide-overs.
- **Pill Badges (`rounded-full` / 9999px):** Status chips, project badges, avatar indicators, and priority tokens strictly employ a pill shape to instantly differentiate metadata from clickable interactive actions.

## Components

### Buttons
- **Primary:** Background `#6366F1`, hover `#4F46E5`, active `#4338CA`. Text `#FFFFFF`, font `label-md`. Shadow: `0 1px 2px rgba(79, 70, 229, 0.2)`. Transition: 150ms ease. Focus: 2px offset with `#6366F1` ring.
- **Secondary:** Surface `#FFFFFF`, border 1px solid `#E2E8F0`, text `#334155`. Hover: background `#F8FAFC`, border `#CBD5E1`, text `#0F172A`.
- **Tertiary / Ghost:** Transparent surface, text `#4F46E5`. Hover: background `#EEF2FF`.

### Input Fields & Controls
- **Text Inputs:** Height 40px, padding `0 12px`, background `#FFFFFF`, border 1px solid `#E2E8F0`, corner radius `0.5rem`. Text `body-md` (`#0F172A`), placeholder `#94A3B8`. Active focus: border `#6366F1`, box-shadow `0 0 0 3px rgba(99, 102, 241, 0.15)`.
- **Checkboxes & Radios:** 18px box, border 1.5px solid `#CBD5E1`, corner radius 4px (round for radios). Checked state: fill `#6366F1`, border `#6366F1`, white checkmark or center pip. Focus ring matching input standard.

### Cards & Work Items
- **Kanban / Project Cards:** Base `#FFFFFF`, border 1px solid `#E2E8F0`, border-radius `0.75rem` to `1rem`, padding `1rem`. Include priority pill top-left, title in `title-md`, subtext in `body-sm`, and bottom row with avatar clusters and relative timestamps (`caption`).
- **Interactive Shift:** On hover, transition `transform: translateY(-1px)` with Level 2 elevation shadow over 200ms.

### Badges & Status Chips
- **Structure:** Pill-shaped (`9999px` radius), height 22px, padding `0 8px`, font `label-sm`.
- **Lavender In-Progress Token:** Background `#EEF2FF`, border 1px solid `#E0E7FF`, text `#4F46E5`.
- **Neutral / Draft:** Background `#F1F5F9`, border 1px solid `#E2E8F0`, text `#475569`.
- **Success / Completed:** Background `#ECFDF5`, border 1px solid `#A7F3D0`, text `#047857`.

### Lists & Navigation
- **Navigation Rails:** Side-item height 36px, radius `0.5rem`, padding `0 12px`. Inactive: text `#64748B`, icon `#64748B`. Active state: background `#EEF2FF`, text `#4F46E5`, icon `#6366F1`, font weight `500`.
- **Data Rows:** Row height 48px, horizontal dividers 1px solid `#F1F5F9`. Hover background `#F8FAFC`.