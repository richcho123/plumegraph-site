---
name: plumegraph-design-constitution
version: "2.0.0"
surface_modes:
  - operate   # Interactive screening workbench, geospatial viewport, regulatory comparator
  - read      # Exported underwriting briefs, methodology notes, audit PDFs
  - persuade  # Institutional overview (strictly subordinate to product utility)
palette:
  paper_canvas: "#FAF9F6"
  surface_white: "#FFFFFF"
  surface_stone: "#F3F1EC"
  ink_primary: "#111315"
  ink_secondary: "#4B5563"
  ink_muted: "#6B7280"
  rule_hairline: "#E5E2DC"
  rule_strong: "#C7C2B8"
  accent_teal: "#0F766E"
  accent_teal_dark: "#115E59"
  terminal_bg: "#111315"
  risk_critical: "#991B1B"
  risk_high: "#B45309"
  risk_moderate: "#1D4ED8"
  risk_low: "#15803D"
typography:
  editorial_display: "Georgia, 'Iowan Old Style', 'Times New Roman', serif"
  ui_sans: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif"
  data_mono: "ui-monospace, SFMono-Regular, Menlo, Consolas, 'Liberation Mono', monospace"
---

# PlumeGraph Design Constitution (`DESIGN.md`)

Canonical visual, structural, and engineering contract for PlumeGraph (`plumegraph.com`). Every customer-facing web interface, interactive workbench, geospatial viewer, and exported underwriting brief must conform to this specification.

---

## 1. Visual Theme & Atmosphere

PlumeGraph is an **institutional environmental intelligence platform** serving commercial real estate lenders, Phase I ESA consultants (ASTM E1527-21), and Pollution Legal Liability (PLL) underwriters.

- **Foundational Lineage:** Combines **Apple HIG** clarity and agency, **Dieter Rams / Vitsœ** restraint (*"Less, but better"*), **Josef Müller-Brockmann** Swiss 12-column grid discipline, **Edward Tufte** high data-ink ratio, **Financial Times** warm editorial authority, and **Linear / Koyfin / CARTO / First Street / LightBox** analytical ergonomics.
- **Primary Surface Mode (`Operate`):** Buyers must be able to inspect real parcel data, test regulatory thresholds, and verify provenance within 5 seconds of landing—without wading through marketing fluff.
- **Quiet Confidence:** Communicate authority through typographic precision, crisp `1px` rules, transparent scoring math, and spatial proof—never through gradients, glassmorphism, drop-shadow card walls, or promotional badges.

---

## 2. Color Palette & Roles (Colorblind-Safe, Restrained)

| Token | Hex | Functional Role |
| :--- | :--- | :--- |
| Warm Paper Canvas | `#FAF9F6` | Primary editorial/workbench ground (FT-inspired warm paper, reduces harsh clinical glare). |
| Crisp Surface | `#FFFFFF` | Analytical data tables, spatial SVG viewport, and interactive input surfaces. |
| Stone Band | `#F3F1EC` | Subtle structural header/footer and table-header tinting; zero heavy drop shadows. |
| Deep Charcoal Ink | `#111315` | Primary editorial headlines, table values, and active interactive controls. |
| Slate Secondary | `#4B5563` | Supporting analytical copy, axis labels, and secondary metadata. |
| Muted Stone | `#6B7280` | Footnotes, timestamps, and null/no-record provenance notes (`>= 4.5:1` contrast on `#FAF9F6`). |
| Hairline Rule | `#E5E2DC` | `1px solid` structural dividers separating grid columns, rows, and panes. |
| Clinical Teal | `#0F766E` | Primary interactive action (`Request 25-Site Pilot`, active parcel selection, selected tab indicator). |
| Risk Critical | `#991B1B` | Enforceable MCL / CA RL exceedance (`>= 2.0x` or binding CERCLA/state violation). |
| Risk High | `#B45309` | Binding MCL exceedance (`1.0x–1.99x`) or high-hazard NAICS (`<= 250m`). |
| Risk Moderate | `#1D4ED8` | Advisory NL exceedance, detection `< MCL`, or `251m–1,000m` NAICS proximity (blue/amber-safe, never red-green only). |
| Risk Low | `#15803D` | Non-detect (`< MRL`) with no nearby high-risk NAICS within `1,609m`. |

**Rule:** Never encode risk by color alone. Always pair color with explicit tier text (`CRITICAL`, `HIGH`, `MODERATE`, `LOW`), numeric exceedance multiples (`2.85x`), or SVG hatch/dash geometry.

---

## 3. Typography & Swiss Grid System

- **Three-Voice Typographic Hierarchy:**
  1. **Editorial Display (`Georgia, 'Iowan Old Style', serif`):** Used sparingly for the masthead/hero statement and major section titles to signal institutional publishing authority (FT lineage). Never italicize arbitrarily or pair with decorative cream/terracotta clichés.
  2. **UI Sans (`-apple-system, BlinkMacSystemFont, ...`):** Body prose (`15px`, `line-height: 1.55`, `max-width: 65ch`), navigation, and form controls.
  3. **Tabular Data Mono (`ui-monospace, SFMono-Regular, ...`):** Mandatory `font-variant-numeric: tabular-nums` on **all** concentrations (`ppt`), exceedance ratios, APNs, PWSIDs, NAICS codes, distances (`m`), and dollar figures. Right-align all numeric table columns.
- **Swiss Grid Discipline:** 12-column desktop layout (`max-width: 1200px`, `24px` gutters) with crisp `1px` vertical and horizontal rules; collapses cleanly to single-column stacked analytical panes at `<= 960px` and `390px` mobile with zero horizontal page overflow.

---

## 4. Analytical, Geospatial & Provenance Standards

1. **Separated Regulatory vs. Physical/Source Risk (First Street Pattern):** Never bury an opaque composite score (`71.2`) without showing its exact decomposition (e.g., *Binding MCL Exceedance Ratio + PWSID Boundary Tier + ECHO/NAICS Inverse-Distance Decay*).
2. **Spatial Proof Above or Near the Fold (CARTO / LightBox Pattern):** Show the actual parcel boundary, PWSID service-area polygon, `250m / 500m / 1,609m` ASTM search rings, and plotted ECHO NAICS emitters with distance/bearing—never empty prose claiming spatial joins.
3. **Interactive Utility Over Static Brochures (Koyfin Pattern):** Clicking a parcel row updates the spatial SVG, exceedance bar chart (Tufte horizontal bullet chart vs. Federal `4.0 ppt` & state MCLs), score breakdown, and live JSON payload simultaneously.
4. **Zero-Placeholder-Data Rule:** Never render `TBD`, `Lorem ipsum`, or fake customer logos/testimonials. Missing analytical data must display `—` with explicit agency sync provenance. Every statutory threshold must link to its primary government URL.

---

## 5. Forbidden AI-Generated Design Failure Modes

Reject and replace any interface exhibiting:
- Generic 2-column SaaS hero + right-hand summary box followed by 3-column pricing cards (`$0` / `$1` / `Custom`).
- Tracked-out ALL-CAPS eyebrow labels (`01 / SECTION NAME`) mechanically repeated above every heading.
- Middle-dot meta strings (`FEATURE A · FEATURE B · FEATURE C`) or `→` arrows on every button.
- Repetitive rounded cards (`border-radius > 4px`) with drop shadows or glassmorphism.
- Opaque marketing claims (*"next-generation"*, *"supercharge"*, *"enterprise-grade"*).
- Mixed-unit unaligned table columns or wrapped endpoint/footer baselines.

---

## 6. Approved Environment Tooling & QA Gate

- **Implementation:** Pure semantic HTML/CSS/vanilla JS (zero external CDN dependencies so pages load instantaneously and work offline/air-gapped), or React/MapLibre/ECharts when building multi-route web apps.
- **Visual Rendering & Pixel Inspection (Sandbox):** Python `weasyprint` + `pypdfium2` -> PNGs at desktop (`1280px`) and mobile (`390px`), inspected directly via `view_file`. (`/usr/bin/chromium --headless` times out in the offline sandbox; `web_browser_agent:actuate` is used for live browser verification on `plumegraph.com`).
- **Mandatory Separation:** The agent that writes the frontend code may never be the sole quality evaluator. Every material release requires an independent design review against this `DESIGN.md`.
