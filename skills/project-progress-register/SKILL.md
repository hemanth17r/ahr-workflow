---
name: project-progress-register
description: >-
  Universal multi-session context handoff and progress synchronization engine. Synthesizes conversation trajectory and disk state into an authoritative continuity register (PRG-XX_YYMMDD_project_slug.md in progress/ and root PROGRESS.md) capturing what was planned, what is done, current completion %, what to do next, and project phasing rules. Enables any new agent in a fresh conversation to read the file and resume work seamlessly without context loss. Trigger ONLY on explicit intent: "write progress md", "update progress md", "sync progress md", "generate progress md", "update progress.md", "write progress.md", "sync progress register", "save progress md", "handoff", or `/project-progress-register`. Strictly forbid triggering on conversational orienting questions ("where are we at", "status update", "catch me up", "recap", "what's next") which must be answered directly in chat without file writes.
---

# Project Progress Register (The Multi-Session Context Relay)

## Core Philosophy: The Zero-Friction Handoff
When conversations get long, reach token limits, or when a user returns to a project after days or weeks, starting a new conversation usually causes **Context Amnesia**. The new agent forgets original constraints, guesses at what is already built, or hallucinates out-of-order features.

This skill creates a **Seamless Context Relay**: whenever triggered, it distills the entire conversation and codebase state into a structured, date-stamped progress register. 

When opening a brand new chat session, the user simply says:
> **"Refer to `progress/PRG-01_...md` (or `PROGRESS.md`) and let's continue."**

The new agent reads that single file and immediately knows:
1. What was originally planned (the overarching vision and core architecture).
2. What is already done (files built and verified capabilities).
3. Exactly how much is completed vs. remaining.
4. What the immediate next step is (so it can pick up the hammer immediately).
5. The core architectural rules (so it doesn't break invariants or rewrite code).

Zero test-runner overhead. Zero slow blocking commands. Fast, pure context distillation.

---

## 1. Naming Standard & Storage Taxonomy (`PRG-XX`)

Every progress sync generates a dated, project-anchored snapshot and updates the root pointer:

### A. The Milestone Snapshot File:
* **Target Location:** `<project_root>/progress/`
* **Naming Formula:** `PRG-<XX>_<YYMMDD>_<short_slug>.md`
  * `PRG-`: Standard progress register prefix (aligns with `SYS-`, `UX-`, `DB-`).
  * `<XX>`: 2-digit sequential index (`01`, `02`, `03`...) tracking major project checkpoints.
  * `<YYMMDD>`: 6-digit timestamp (e.g. `261129` for Nov 29, 2026).
  * `<short_slug>`: Crisp 2–3 word snake_case label of the milestone (do NOT repeat the project name since the file already lives inside `<project>/progress/`).
* **Example:** `helphive/progress/PRG-02_261129_global_gps.md`

### B. The Root Pointer (`PROGRESS.md`):
* Simultaneously update `<project_root>/PROGRESS.md` to mirror the latest milestone snapshot. This guarantees anyone landing on the repository root sees the active state, completion status, and next immediate step in 1 click.

---

## 2. Strict Trigger Boundary: Conversational Recaps vs. File Writes

* **Conversational Orienting Queries (Zero File Writes, Chat Only):**
  * When the user asks: *"where are we at?"*, *"catch me up"*, *"what's the current state?"*, *"quick recap"*, *"what are we doing next?"*, or *"refresh my memory"*:
  * **DO NOT** trigger this skill.
  * **DO NOT** write, overwrite, or touch `PROGRESS.md` or create any files.
  * Answer directly in chat with 2–3 dense, high-signal bullet points giving immediate orientation.
* **Explicit Progress Document Sync & `R21+` Threshold Confirmation (Trigger Skill & Write Files):**
  * Trigger ONLY when the user explicitly commands syncing/documenting progress (e.g. *"write progress md"*, *"update progress.md"*, *"sync progress register"*, *"save progress md"*, *"handoff"*, `/project-progress-register`), OR replies *"sync"* to an `R21+` **`🧠 Sync Progress?`** callout (`N > 20`).
  * **Never** ask for or auto-run handoff syncs at `R1–R20` unless the user explicitly triggers it; start surfacing the 1-line **`🧠 Sync Progress?`** question only once `N > 20` (`R21+`).

---

## 3. The 5 Mandatory Sections of the Progress Register

Every generated `PRG-XX_...md` (and `PROGRESS.md`) MUST contain these 5 sections designed specifically for the next agent:

### Section 1: Executive Master Dashboard & Progress Tracker
* **Infra & Deploy Target (Mandatory):** 1-line pin of `Host` (e.g. Cloudflare Pages, Vercel), `Live URL`, `Repo` (`git remote -v`), `Backend/DB`, and `CLIs` (`wrangler`, `supabase`, `gh`) so future sessions never guess deploy targets.
* **Universal 4-File Project Memory:** Pair `MOSS` (cross-project index) with `PROGRESS.md` (status/infra), `IMPORTANT_POINTS.md` (quotas/limits), and—for multi-module apps—`SYSTEM_MAP.md` using the **4-Tier Lego-Block Standard**: `[LIVE]` (in prod), `[FUTURE]` (built, flag-gated), `[REPURPOSED]` (adapted from earlier era/project), `[ARCHIVE]` (reference only) so agents reuse existing blocks instead of rebuilding.
* Architectural sequence: e.g. `MOSS (100%) ──▶ SNOW (100%) ──▶ FORGE (0%: NEXT) ──▶ MCP (0%) ──▶ MLUE (0%)`.
* Progress breakdown table:
  * `Pillar / Phase`
  * `Architectural Role`
  * `Status` (`COMPLETED (100%)`, `IN PROGRESS`, `PENDING`)
  * `Key Deliverables & Files` (what was actually built and verified)
* Clear total completion estimate.

### Section 2: What Was Planned (Master Vision & Pillars)
* Crisp 1–2 paragraph summary of the overarching project vision, problem being solved, and master design pillars.
* Prevents the next agent from proposing generic, off-vision libraries or SaaS solutions.

### Section 3: What Is Done (Verified Milestones & Codebase State)
* Breakdown of each completed phase.
* Exact file paths with clickable links (`[file.py](file:///...)`).
* Concrete mechanisms, protocols, and database schemas established.

### Section 4: What Is Left & Remaining Roadmap
* Clean dependency flowchart (Mermaid) of remaining phases.
* Detailed bullet points for pending phases with collapsed 2–3 sub-phase slices.

### Section 5: Immediate Next Action & Phasing Rules (The Hand-Off Instructions)
* **Immediate Next Action:** The exact first command, file to create, or sub-phase to start right now. The next agent can read this line and execute immediately without asking questions.
* **Codified Phasing Rules:**
  1. *Movement First, Casing Second:* Build storage -> transit -> compute -> API -> UI. Zero UI before database/sockets.
  2. *The Downstream Rewrite Litmus Test:* Never create sub-phases that force refactoring earlier files for ingress checks or small guards ($<20$ lines). Merge them into Slice 1.
  3. *Single-Port Multiplexing:* Never split services on the same daemon onto multiple network ports.
  4. *Hardware Reality Protocol:* Avoid transport methods known to fail on target devices (e.g. mobile hotspot UDP multicast).
  5. *Zero Frontend Mocks:* Every feature must render authentic records from the database.

---

## 4. Mandatory Chat Deliverable: The 1-Click Handoff Prompt

Whenever this skill executes to write or update the progress register, the agent's chat reply **MUST ALWAYS conclude with an explicit "1-Click Handoff Prompt" wrapped inside a single copyable raw text code block (` ```text `)**.

This guarantees the user can click the copy icon with 1 click and paste it directly into the first turn of a fresh conversation without manual typing:

````markdown
### 1-Click Handoff Prompt

When opening your next conversation, paste this directly into the first turn:

```text
[Context Meter: R0/16]
We are continuing work on <project_name>.
Review the authoritative progress register before taking any action:
file:///<absolute_path_to_PROGRESS.md>

Current Status: <1-line summary of completed & verified milestones>.
Briefly summarize what you understood from the progress register and wait for my next instruction.
```
````

---

## 5. Mandatory MOSS Delta Sync (Pointer-Only, `<=4 KB`)

Immediately after writing `PRG-XX` and updating `PROGRESS.md`, synchronize **only new or changed** context into `~/.moss` so future sessions resolve project/subsystem lookups in 1 hop (`<300ms`):

1. **Check Existing Index:** Run `taiga --json moss find <project_or_subsystem>` first to avoid duplicate notes.
2. **Upsert Pointer Notes Only:** For any new/changed subsystem, architecture pivot, or deliverable missing from MOSS, upsert a compact **`<=4 KB`** pointer note (`taiga --json moss note --title "<Project>_<Subsystem>.md" --upsert --tag <existing_tags> "<compact pointer text>"`) — **never** dump full `PROGRESS.md` prose into MOSS.
3. **Sync Structured Facts:** Attach/replace routing triples via `taiga --json moss fact set <subject> <predicate> <object> --replace --entity <id>` (`summary`, `local_path`, `status`, `paused_scope`).
