---
name: interpretive-ui-audit
description: >-
  Universal audit and refactoring engine to strip all instructional prose, onboarding tutorials, and hand-holding clutter from any existing web or mobile project. Enforces the 3-Tier Distribution Architecture (external social/video funnel trains users off-surface; primary canvas remains a 100% subtractive, self-explanatory instrument; critical caveats tuck into subtle on-demand info sheets). Trigger whenever asked to "run interpretive ui audit", "interpretive ui audit", "interpretive audit", "zero tutorial audit", "strip tutorials", "strip instructional clutter", "remove hand holding", "audit for tutorial copy", or "make project interpretive".
---

# Universal Interpretive UI & Zero-Tutorial Audit Standard

## 1. The Core Philosophy: The External-Funnel Invariant

Amateur software assumes users arrive blind and helpless, cluttering every surface with training wheels, button manuals, and patronizing instructions (*"Tap here to..."*, *"Click to create..."*, *"Speak to add notes..."*).

**High-conviction, creator-led, and Big-Tech software operates on the 3-Tier Distribution Architecture:**

```
┌─────────────────────────────────┐
│ TIER 1: OFF-SURFACE FUNNEL      │  External video demos, Instagram/social walkthroughs,
│ (Education & Mental Models)     │  and docs educate the user BEFORE they enter the app.
└───────────────┬─────────────────┘
                ▼
┌─────────────────────────────────┐
│ TIER 2: THE SOVEREIGN CANVAS    │  The primary screen is a 100% subtractive, confident
│ (Hardware-Grade Instrument)     │  instrument. ZERO tutorial prose. Zero "tap here".
└───────────────┬─────────────────┘
                ▼
┌─────────────────────────────────┐
│ TIER 3: CONTEXTUAL OVERLAYS     │  Subtle, cluster-scoped (i) sheets or detail modals
│ (Quiet On-Demand Safety Net)    │  (Instagram Geometry Standard) hold rules on demand.
└─────────────────────────────────┘
```

A Ferrari does not have *"press here to accelerate"* painted on the gas pedal. Once a user lands on the working surface, training copy is cognitive clutter that degrades immersion and signals design insecurity.

---

## 2. The 8 Over-Explaining Traps (The Scythe Pass)

Whenever conducting an Interpretive UI Audit across any codebase (React, Next.js, Vue, Svelte, HTML/Canvas, Flutter), scan for and ruthlessly eliminate these 8 traps:

### Trap 1: The "Helpful Empty State" Manual
* ❌ **The Anti-Pattern**: Printing instructional sentences when a list, canvas, or table is empty:
  - *"No notes yet. Tap Friday or speak to map notes, people, and intents."*
  - *"Your dashboard is empty! Click the button below to create your first project."*
* ✅ **The Fix**: **Delete the instructional copy.** Render solely the pristine spatial anchor, clean grid, or minimalist coordinate reticle. High-conviction software lets the empty state breathe.

### Trap 2: Verb & Action Button Over-Labeling
* ❌ **The Anti-Pattern**: Stamping user manuals directly onto buttons, badges, or pills:
  - `F.R.I.D.A.Y. ONLINE // TAP TO ENGAGE`
  - `Click here to submit your application`
  - `Press enter to send message`
* ✅ **The Fix**: Strip down to pure status telemetry or icon-anchored intent:
  - `F.R.I.D.A.Y. // STANDBY`
  - `Submit Application`
  - Minimal send glyph (`↗` or icon).

### Trap 3: Didactic Body Paragraphs on Dashboards & Cards
* ❌ **The Anti-Pattern**: Writing multi-line blurbs explaining what a component does:
  - *"This module syncs your local clipboard across registered Wi-Fi devices in real-time."*
* ✅ **The Fix**: Delete the paragraph entirely. Use a crisp 2–4 word categorical archetype:
  - `Real-Time Transit Bridge`

### Trap 4: The Apologetic / Meta Hero Blurb
* ❌ **The Anti-Pattern**: Giant headings and subtitle paragraphs welcoming the user or explaining why the page exists:
  - *"Welcome to your personal computing hub! Here you can organize your life..."*
* ✅ **The Fix**: Delete the subtitle. Lead immediately into the interactive workspace or filter controls.

### Trap 5: The Meta-Reminder Echo (Hand-Holding Preambles)
* ❌ **The Anti-Pattern**: Conversational preambles before forms, tables, or rule sets:
  - *"Keep these 3 reminders in mind before continuing:"*
  - *"Here is how this calculation works:"*
* ✅ **The Fix**: Delete the preamble. Let the cards or headers provide 100% of the cognitive structure.

### Trap 6: Redundant State & Identifier Echoes
* ❌ **The Anti-Pattern**: Repeating the entity name or state in adjacent pills:
  - Tag: `[ACTIVE]` directly next to a green status dot with label `Active Server`.
* ✅ **The Fix**: Keep strictly ONE visual anchor. Delete redundant duplicate indicators.

### Trap 7: Decorative Box & Pill Wrappers
* ❌ **The Anti-Pattern**: Wrapping plain labels, numbers, or static text inside gray or colored background pills to look "designed".
* ✅ **The Fix**: Delete the wrapper box. Let plain typography sit cleanly on the canvas with optical hierarchy.

### Trap 8: Additive Stacking (Feature/Policy Accumulation)
* ❌ **The Anti-Pattern**: When introducing a rule or caveat, adding text across multiple surfaces simultaneously (caption + tooltip + modal + footer notice).
* ✅ **The Fix**: Enforce **Net-Zero Surface Expansion**. Pick ONE touchpoint: a subtle on-demand `(i)` button that opens a tactile sheet.

---

## 3. The 3-Step Audit & Refactoring Protocol

When triggered to run an Interpretive UI Audit on a project or screen:

### Step 1: Exhaustive Inventory Extraction
Search all screen components for didactic keywords and regex patterns:
- Regex: `/\b(tap to|click to|press to|speak to|how to|welcome to|no .* yet|getting started)\b/i`
- Inventory all empty-state components, action button labels, card subtitles, and informational banners.

### Step 2: Ruthless Scythe & Demotion Pass
For every item identified:
1. **Can it be deleted with zero functional loss?** $\to$ **DELETE IT IMMEDIATELY.** (Applies to 90% of tutorial copy).
2. **Is it a critical operational constraint** (e.g. payout schedule, irreversible deletion warning)? $\to$ **Demote to Tier 3**: tuck it into a single cluster-scoped `(i)` button opening an on-demand sheet (1 crisp sentence, host design tokens).
3. **Is it an empty state?** $\to$ Strip all text down to a clean visual reticle or quiet spatial coordinate.

### Step 3: Verification & Screen Journey Reporting
- Inspect physical screen in browser/DevTools.
- Verify zero tutorial verbs or hand-holding manuals appear on the primary surface.
- Report completion using the universal 2-field standard:
  - **After**: Surgical removal and demotion to subtractive coordinates and on-demand sheets.
  - **Improvement**: Clean, distraction-free physical screen proof aligned with the 3-tier distribution model.
