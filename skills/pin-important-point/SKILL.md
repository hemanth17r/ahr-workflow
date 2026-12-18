---
name: pin-important-point
description: >-
  Ruthlessly distills durable numbers, cost ceilings, API quotas, hard limits, and settled project facts from the immediate answer into 1-line bullets inside the workspace's IMPORTANT_POINTS.md. Triggers automatically whenever a turn establishes a hard project limit/quota/cost ceiling (per GEMINI.md Auto-Capture Signal Watcher), or explicitly on: "pin this", "pin point", "add to important points", "save this point", "save this number", "log important", "log this fact", or "update important points".
---

# Pin Important Point (`IMPORTANT_POINTS.md` SSOT)

## Purpose
Maintain a zero-fluff, 1-line-per-fact project cheat sheet (`IMPORTANT_POINTS.md` in the workspace root) so the user never has to re-ask recurring cost ceilings, API limits, capacity numbers, or hard system constraints.

## Workflow
1. **Scan the Immediate Answer:** Look only at the facts, numbers, limits, or rules just established in the preceding conversation.
2. **Apply the Ruthless Qualifier Filter:**
   - **Keep ONLY** durable numbers, cost/free-tier ceilings, hard technical limits, or non-obvious settled constraints the user would otherwise look up or ask again.
   - **Drop** all explanations, code walkthroughs, temporary debugging noise, and anything obvious.
   - Usually **1 line** qualifies; strictly **never add more than 3 lines** per trigger. If nothing truly qualifies, say so instead of padding.
3. **Compress to 1 Line per Fact:**
   - Format strictly as: `- **Short Label:** Exact or tight rough number/limit (brief parenthetical qualifier if essential).`
   - Keep it scannable in 1 second.
4. **Upsert (Zero Duplicates):**
   - Read `<workspace_root>/IMPORTANT_POINTS.md` first (create it if missing with a clean `# Important Points` header).
   - Group bullets under concise 2–3 word headings (e.g., `## Quotas & Costs`, `## Limits & Scale`, `## Product & Rules`).
   - If a bullet for the same metric/topic already exists, **update/replace it in place** rather than adding a duplicate.
5. **Confirm Briefly:** Link `[IMPORTANT_POINTS.md]` and quote the exact line(s) added or updated in 1–2 lines total.
