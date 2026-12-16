---
name: save-to-moss
description: >-
  Distills the concise core lesson or decision from strictly the immediate preceding prompt and answer, reuses existing MOSS tags, and saves it directly into your local MOSS library via CLI. Trigger on: "save to moss", "moss this", "log to moss", "note to moss", "add to moss", "capture to moss", or "save lesson to moss".
---

# Save to MOSS (Immediate-Turn Knowledge Capture)

## Purpose
Capture high-signal takeaways from the immediate prompt + answer directly into your local MOSS vault (`~/.moss`) with consistent multi-tag taxonomy—zero full-conversation bloat and zero file-dump noise.

## Workflow
1. **Scope Strictly to the Immediate Turn:**
   - Scan **only** the immediately preceding user prompt and assistant response.
   - Ignore older conversation turns unless explicitly pointed to by the user.
2. **Distill to 10/10 Signal:**
   - Strip greetings, temporary debugging errors, and filler.
   - Compress the core insight, decision, or rule into **1–3 crisp sentences** and a short PascalCase/underscore title (`<Topic_Title>.md`).
   - If the immediate turn contains no durable insight worth keeping, tell the user instead of padding a low-value note.
3. **Check Existing Tags First (Zero Taxonomy Drift):**
   - Run:
     `moss tags --json`
   - Reuse exact existing tag names (e.g. `#software`, `#cli`, `#notes`) instead of inventing near-duplicates (`#superpower` vs `#superpowers`), and add 1–3 concise lowercase topic tags as needed.
   - When adding tags, prefer a natural **Broad → Narrow** order where helpful (e.g. `--tag project --tag cli --tag notes --tag future`) to keep things organized—as a lightweight habit, not a rigid rule.
   - Note: pass tag names without `#` (or quoted) in PowerShell `--tag <name>` so PowerShell never treats `#` as a comment; the CLI normalizes `#` automatically.
4. **Save Directly to MOSS:**
   - Execute:
     `moss note "<distilled_note>" --title "<Topic_Title>.md" --tag <t1> --tag <t2> --json`
   - If the note contains quotes or multiple lines, pipe it safely via stdin (`@' ... '@ | moss note --title ... --tag ... --json`).
5. **Confirm Briefly:**
   - Report strictly in 2–3 lines: short ID (`entity_id[:8]`), title, final tags, and exact saved text.
