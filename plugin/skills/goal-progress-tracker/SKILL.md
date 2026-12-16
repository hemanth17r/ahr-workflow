---
name: goal-progress-tracker
description: >-
  Universal goal-first visual progress tracker for multi-part builds, workflows, briefs, and projects. Anchors on the explicit Goal (asking straight if unclear), opens with a % Ready loading bar, enforces one single combined table (never split/duplicate tables) in plain English, and names the single Next Step. Skips casual Q&A and trivial 1-step/CSS tweaks.
---

# Goal Progress Tracker (Visual Single-Table Protocol)

## Core Mandate
To the maximum extent appropriate, every multi-part build, scoping brief, and progress update must be **goal-aligned, plain-English, and anchored in one single table with a `% Ready` loading bar**—replacing walls of text and multi-table clutter with instant visual clarity.

---

## 1. Contextual Trigger Gate (When to Fire vs. Stay Silent)

### Fires Automatically When:
- Starting, scoping, briefing a part, or updating progress on any **multi-part goal** ($\ge 2$ components, phases, or dependencies across code, infra, setup, or product).
- Transitioning between parts of an active build (showing the new `%` jump).
- The user asks what is needed, what a part entails, where things stand, or what comes next.

### Strictly Stays Silent When:
- Casual Q&A, conceptual explanations, or single-fact lookups.
- Trivial single-step edits (e.g., CSS color/spacing tweaks, copy edits, typo fixes, 1-line bug patches).

---

## 2. The 5 Non-Negotiable Rules

1. **Goal Clarification Gate:** Never guess an ambiguous objective. If the end goal is unclear from the conversation, **ask straight in 1 sentence** before breaking down parts or writing code.
2. **Loading Bar First:** Every response starts with `### Goal: <1-line Goal>` and `**Progress:** [█████░░░░░] XX% Ready` (10-block bar: `█` filled, `░` empty; honest binary math `round(ready / total * 100)%`).
3. **One Single Combined Table (No Split Tables):** Put everything into **one** clean table. Strictly forbid splitting "what we build" and "how we verify/pass gate" into two separate tables—merge verification right into the last column. Use scannable status markers (`✅ READY`, `🟡 NEXT`, `⬜ MISSING (MVP)`, `⏭️ LATER`) so priority and state pop at a glance.
4. **Plain-English Clarity:** Describe each piece/part in everyday plain language—zero unexplained jargon or filler prose outside the table.
5. **Optional `⚠️ Risk:` + Single Next Step:** If a real blocker or architectural risk exists, add one crisp `⚠️ **Risk:** ...` line above `➡️ **Next Step:**`. Always end with one crisp line naming the immediate next step (and the `%` it unlocks).

---

## 3. Standard Visual Templates (Pick One — Never Both)

### Template A: Overall Goal Status (Ready vs. Missing)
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

### Template B: Single-Part Brief (What + Pass Gate Combined)
```markdown
### Goal: <Clear 1-line Goal>
**Progress:** `[███████░░░] 67% Ready` — **Part N** unlocks **83%**

| # | Piece | What We Are Building | How We Verify It’s Ready |
| :---: | :--- | :--- | :--- |
| **1** | **<Piece>** | <Plain-English capability> | <Exact check/proof that passes> |
| **2** | **<Piece>** | <Plain-English capability> | <Exact check/proof that passes> |

➡️ **Next Step:** Say **"go"** to build **Part N**.
```
