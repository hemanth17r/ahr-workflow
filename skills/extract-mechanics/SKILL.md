---
name: extract-mechanics
description: >-
  Universal standard for reverse-engineering and extracting underlying product mechanics, interaction geometry, and psychological invariants from external apps, tools, or screenshots (Meta, Apple, Stripe, Linear, etc.) without copying foreign styling, themes, or surface paint. Decouples behavior from aesthetic, strictly enforces Host Token Confinement, and produces an actionable implementation blueprint for ANY software project. Trigger whenever asked to "extract mechanics", "teardown this", "what can we take from this", "borrow mechanics", "break down this app", "deconstruct this screen", "mechanics over paint", or when an external app/tool reference or screenshot is shared for inspiration.
---

# Universal Mechanism Extraction Standard: Borrow the Mechanics, Never the Paint

## 1. The Core Law: Principle Over Literalism

Amateur developers and designers copy **the paint**: they see an Instagram or Linear screen and copy the exact dark-mode backgrounds, neon accents, font families, and corporate marketing text. This creates a fragmented Frankenstein interface that clashes with the host application.

**World-class systems engineering does the exact opposite:**
> **"Strip away the surface paint, extract the fundamental interaction geometry and cognitive psychology, and implement the mechanics 100% inside the host project's design system."**

Whenever analyzing an external application, screen reference, tool, or screenshot, run this protocol to separate the **invariant mechanics** from the **disposable styling**.

---

## 2. The 4-Step Universal Extraction Protocol

Execute these 4 steps in order for every external teardown or reference:

```
[ 1. PSYCHOLOGY ] ──► [ 2. DISCARD PILE ] ──► [ 3. EXTRACTED INVARIANTS ] ──► [ 4. HOST BLUEPRINT ]
(Why it feels good)     (Kill foreign paint)    (Geometry & Typography)       (Apply to host project)
```

### Step 1: The Psychological Hook (Why It Works)
Identify the exact human cognitive friction the external feature solves:
* **Scanning Speed**: Does it allow an F-scan pattern (reading key terms in <1 second)?
* **Cognitive Offloading**: Does it keep the main canvas clean while offering on-demand clarity (progressive disclosure)?
* **Zero Speed Penalty**: Does it protect power users from sluggish navigation or modal blockers while supporting beginners?
* **Thumb Zone / Tactile Physics**: Does it meet the user where their hands already rest without long cross-screen reaches?

### Step 2: The Discard Pile (Strictly Ban the Paint)
Explicitly inventory and discard all foreign branding, surface styling, and platform gimmicks:
* ❌ **Foreign Colors & Themes**: Never inherit dark mode, external brand hues (e.g. Meta blue, Spotify neon, Stripe purple), or foreign surface contrasts unless the host project natively uses them.
* ❌ **External Microcopy & Corporate Jargon**: Discard terms specific to the reference app (e.g. "Accounts Centre", "Reel Session", "Meta Business Suite").
* ❌ **Superfluous Cosmetic Bloat**: Delete decorative glow effects, pill wraps around plain text, foreign iconography sets, or nested card wrappers.

### Step 3: The Extracted Invariants (The Mechanics to Steal)
Isolate the structural rules that make the feature mechanically superior:
1. **Cluster-Scoped Anchoring**:
   * Does it use one single trigger per semantic group instead of cluttering every single element with icons ("anti-icon acne")?
2. **Typographic Hierarchy & Optical Contrast**:
   * **Title**: Bold, high contrast, 1-2 words for instant scanning (`font-bold`, full-contrast token).
   * **Descriptor**: Subordinate, regular weight, 1-2 concise sentences (`text-xs` / `text-sm`, muted-contrast token).
3. **Overlay & Motion Geometry**:
   * Where does it spawn (bottom sheet on mobile, anchored popover on desktop)?
   * How is it dismissed (outside tap, drag-down grabber handle, ESC key)?
   * Does it preserve background state, scroll coordinates, and route URLs without reloading?
4. **Footnote & Edge-Case Architecture**:
   * Are caveats or footnotes (e.g. "unavailable data") tucked into a quiet single-line legend at the bottom rather than repeated across every item?

### Step 4: The Host Blueprint (Agnostic Translation)
Map the extracted mechanics directly into the host project's architecture:
* **Host Design Tokens**: Map surfaces, borders, radii, fonts, and colors strictly to the host app’s existing design system tokens.
* **Component Architecture**: Define the reusable trigger, modal/sheet container, and content data structure.
* **Target Screen Placement**: Identify the exact domain, screen, or table in the host project where this pattern eliminates confusion.

---

## 3. The 3 Universal Invariants of High-Signal UI

Every extracted pattern must satisfy these 3 gates before entering production:

### Invariant 1: Host Token Confinement Gate
No external design token may cross into the host application. Every border-radius, font weight, background opacity, and color variable must resolve to the host project's CSS variables, Tailwind tokens, or theme registry.

### Invariant 2: The 1-Second Glance Ratio
The visual weight ratio between primary labels and supporting descriptions must be $\ge 2:1$ in perceptual contrast. An operator scanning the sheet or card vertically must be able to read all bold titles in under 1 second without being forced to read the body copy.

### Invariant 3: Single-Axis Cluster Anchoring
Auxiliary triggers (like an `(i)` button, chevron, or filter tag) must anchor beside the cluster header without knocking primary content off its vertical alignment axis. If an interface introduces $\ge 3$ lifecycle states or metrics, group them under one scoped helper rather than attaching individual helpers to each child.

---

## 4. Standard Deliverable Format

When responding to an extraction or teardown request, report findings using this exact high-signal structure:

1. **The Core Mechanic**: 1–2 sentences defining the underlying user psychology and interaction pattern.
2. **The Discard Pile**: Bulleted list of foreign styling, brand colors, and corporate copy to strictly eliminate.
3. **The Extracted Invariants**:
   * *Anchor & Placement*: Where the trigger sits and why.
   * *Typographic Contrast*: The bold-to-muted scanning ratio.
   * *Overlay Physics*: The sheet/popover dismissal and thumb-zone geometry.
4. **Host Application Blueprint**: The exact host tokens, component structure, and target screens in the current project where this mechanic should be implemented.

---

## 5. Canonical Case Study: The Instagram Contextual Info Architecture

This is the standard reference implementation of Mechanism Extraction across any project.

### The Problem It Solves
Amateur dashboards either drown the screen in didactic explanatory text, pepper every chip with ugly info icons ("icon acne"), or provide zero explanations, forcing users to guess complex metrics or lifecycle states.

### The 3 Mandatory Trigger Thresholds (When to Auto-Introduce)
1. **Trigger A (Multi-State Lifecycle & Filters)**: Whenever an interface introduces $\ge 3$ lifecycle states, operational stages, or non-obvious filter buckets (e.g. `Active`, `Pending`, `Ready`, `Completed`, `Suspended`).
2. **Trigger B (Dense Aggregate KPI Dashboards)**: Whenever a screen renders $\ge 4$ aggregate metric cards or domain-specific calculation metrics (e.g. `Gross GMV`, `Catalog SKUs`, `Shoppers`, `Live Sync`).
3. **Trigger C (Multi-Constraint Configuration Panels)**: Whenever a form or settings screen configures multi-parameter constraints (e.g. geofences, minimum thresholds, delivery fees, commission splits).

### The Cluster-Scoped Sweet Spot (Anti-Icon Acne Gate)
* **Single Group Anchor**: Exactly **ONE subtle `(i)` button per semantic cluster or section header** (e.g. right beside "Marketplace Overview", "Orders", or the filter row).
* **Strictly Banned**: Attaching individual `(i)` icons to each metric card, chip, or input field.

### The 3 Strict Pitfall Defenses
1. **Zero Essay Invariant**: Every description must be strictly 1 crisp sentence (8–15 words). Didactic paragraphs and essay writing are strictly prohibited.
2. **Host Token Confinement**: Never copy Instagram's black/dark mode or foreign brand themes. The sheet must strictly derive from the host project's colors, background tokens, border radius, and typography.
3. **Adaptive Content Geometry**:
   * *State & Metric taxonomies*: High-contrast bold title (for 1-second F-scanning) + muted 1-sentence description underneath.
   * *Operational rules / Sequential steps*: Compact single-line bullet points without redundant sub-headers when a separate heading is overkill.
   * *Footnote Architecture*: Edge-case caveats or sync info (e.g. `"- scalar aggregates calculated in real-time from PostgreSQL"`) parked into a quiet single-line footer at the bottom.

### Mobile-First Tactile Geometry
* **Mobile (`< sm`)**: Always a tactile bottom sheet sliding up from the bottom with a grabber handle directly under the thumb.
* **Desktop (`sm:`)**: Elegant centered card dialog or anchored popover.
* **Non-blocking**: Tap backdrop, grabber drag-down, or ESC key to dismiss in 0ms without lost scroll position or route reloads.
