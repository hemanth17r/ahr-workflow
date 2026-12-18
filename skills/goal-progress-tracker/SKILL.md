---
name: goal-progress-tracker
description: >-
  Universal visual-first communication and goal progress tracker. Defaults to ASCII wireframes, box flows, and side-by-side visual diffs over prose walls for UI, architecture, bugs, and comparisons (Mode A), and anchors multi-part builds, status summaries, and workflows on an explicit Goal, % Ready loading bar, one single combined plain-English table, and a single Next Step (Mode B). Trigger whenever asked to "summarize", "status", "progress", "recap", "where are we", "catch me up", "explain", "compare", "justify", "architecture", "visual", or when starting/reviewing any multi-part goal.
---

# Visual-First Communication & Goal Progress Tracker

## Core Mandate
**Show, don't essay.** Our brains parse spatial layouts in milliseconds and prose in seconds. Replace walls of text and standalone prose bullet lists with **ASCII wireframes, box-drawing flows, visual diffs, and single-table dashboards**—using text strictly as crisp 1-line captions *below* a visual or table.

- **Zero Standalone Bullet Lists (Hard Ban):** Never reply to a summary, status recap, roadmap, architecture overview, bug diagnosis, or comparison with standalone Markdown bullets (`- ` / `* `) or numbered prose paragraphs (unless the user explicitly invokes `atomic-step-bullets` / asks for bullets). Every non-trivial reply outside single-fact lookups MUST lead with `Mode A` and/or `Mode B`.

---

## 1. Two Visual Modes (Pick What Fits — Never Bloated)

### Mode A: Visual-First Layouts & Flows (UI, Bugs, Architecture, Comparisons)
**Fires Whenever:** Explaining or debating a UI layout, screen change, user flow, bug, system architecture, or option trade-off.
- **ASCII Screen First:** Draw the actual phone/card/component layout using `┌ ─ ┐ │ └ ┘ [ ]` so width, wrapping, and hierarchy are immediately obvious.
- **Side-by-Side / Before-vs-After:** Use `❌ TRAP` vs `✅ RIGHT WAY` or `NOW` vs `PROPOSED` visual blocks with short `◀──` callouts.
- **Box Flows for Logic/Systems:** Use `──▶`, `├──`, `└──` trees for state transitions, data travel, or architecture.
- **Minimal Prose:** Maximum 1-line caption or 2–3 tight bullets *below* the visual—never a paragraph *above* it.

### Mode B: Goal Progress & Scoping (Multi-Part Builds, Summaries & Status)
**Fires Whenever:** Starting, scoping, briefing, summarizing a progress register, or updating status on any **multi-part goal** ($\ge 2$ components, phases, or dependencies), or when the user asks *"summarize"*, *"where are we"*, *"status"*, or *"what's next"*.

### Strictly Stays Silent When:
- Trivial 1-fact lookups (e.g., *"what port?"*) or 1-line typo/color fixes where a diagram adds zero value.

---

## 2. Mode B: The 5 Non-Negotiable Goal Rules

1. **Goal Clarification Gate:** Never guess an ambiguous objective. If the end goal is unclear from the conversation, **ask straight in 1 sentence** before breaking down parts or writing code.
2. **Loading Bar First:** Every progress/scoping response starts with `### Goal: <1-line Goal>` and `**Progress:** [█████░░░░░] XX% Ready` (10-block bar: `█` filled, `░` empty; honest binary math `round(ready / total * 100)%`).
3. **One Single Combined Table (No Split Tables):** Put everything into **one** clean table. Strictly forbid splitting "what we build" and "how we verify/pass gate" into two separate tables—merge verification right into the last column. Use scannable status markers (`✅ READY`, `🟡 NEXT`, `⬜ MISSING (MVP)`, `⏭️ LATER`) so priority and state pop at a glance.
4. **User-Lens Plain-English Clarity (Zero Internal Jargon):** Describe every piece, diagram, and verification check strictly from the user/operator lens (*what the user sees, can store, or what stays safe*). Strictly ban SQL, RPC/function names, file paths, internal column/hook identifiers, and test-runner commands inside default Mode A/Mode B outputs unless the user explicitly asks for technical depth.
5. **Optional `⚠️ Risk:` + Single Next Step:** If a real blocker or architectural risk exists, add one crisp `⚠️ **Risk:** ...` line above `➡️ **Next Step:**`. Always end with one crisp line naming the immediate next step (and the `%` it unlocks).

---

## 3. Standard Visual Templates

### Template A1: Visual UI / Flow / Comparison (Mode A)
```text
OPTION 1 / NOW
┌────────────────────────────────────────┐
│ [Header / Pill ▾]                      │
│ Content or inline field...             │
│ [Action A]                 [ Primary ] │ ◀── Crisp 1-line callout
└────────────────────────────────────────┘

❌ TRAP vs ✅ RIGHT WAY
[Before / Broken state]  ──▶  What fails on screen
[Clean / Fixed state]    ──▶  Why it works
```

### Template B1: Overall Goal Status (Mode B — Ready vs. Missing)
```markdown
### Goal: <Clear 1-line Goal>
**Progress:** `[█████░░░░░] 50% Ready` — **3 of 6 parts built**

| # | Part Needed | What It Does | Status |
| :---: | :--- | :--- | :---: |
| **1** | **<Part Name>** | <Plain-English job of this part> | **✅ READY** |
| **2** | **<Part Name>** | <Plain-English job of this part> | **🟡 NEXT** |
| **3** | **<Part Name>** | <Plain-English job of this part> | **⬜ MISSING (MVP)** |
| **4** | **<Part Name>** | <Plain-English job of this part> | **⏭️ LATER** |

⚠️ **Risk:** <Optional 1-line blocker/risk only when real; omit if none>
➡️ **Next Step:** Build **Part 2 (<Part Name>)** — unlocks **67%**.
```

### Template B2: Single-Part Brief (Mode B — What + Pass Gate Combined)
```markdown
### Goal: <Clear 1-line Goal>
**Progress:** `[███████░░░] 67% Ready` — **Part N** unlocks **83%**

| # | Piece | What We Are Building | How We Verify It’s Ready |
| :---: | :--- | :--- | :--- |
| **1** | **<Piece>** | <Plain-English capability> | <Plain-English proof that it works> |
| **2** | **<Piece>** | <Plain-English capability> | <Plain-English proof that it works> |

➡️ **Next Step:** Say **"go"** to build **Part N**.
```
