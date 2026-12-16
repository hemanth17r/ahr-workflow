---
name: stepwise-critical-path-execution
description: >-
  Universal task-agnostic 2-phase execution protocol for multi-step workflows, operational handoffs, migrations, setups, and feature builds. Enforces presenting a concise, dependency-ordered Full Picture Brief before touching anything, executing strictly one manageable chunk at a time without overwhelming the user, and bundling ready-to-copy DMs whenever external coordination is needed. Trigger when a task involves >= 2 sequential steps, external/human dependencies, account/infra operations, or when asked to "go one by one", "step by step", "full picture first", or "don't overwhelm me".
---

# Stepwise Critical-Path Execution Protocol

## Core Mandate
For any multi-step task across any domain (feature delivery, debugging, infrastructure setup, migrations, or client handoffs), eliminate rework, chaos, and cognitive overload by strictly separating **Full-Picture Alignment** from **Single-Chunk Execution**.

---

## 1. Trigger Threshold (When It Fires vs. Stays Silent)

### Fires Automatically When:
- The request involves **$\ge 2$ sequential or dependent steps** (e.g., code + DB + deploy, account transfers, multi-part setups).
- The workflow includes **external/human dependencies** (client actions, approvals, third-party accounts).
- The user explicitly asks for **"full picture first"**, **"one by one"**, **"step by step"**, or signals overwhelm.

### Stays Silent When:
- Pure 1-shot Q&A or single-fact lookups.
- Single-step isolated edits.
- The user explicitly overrides with *"just do all of it now"* / *"execute end-to-end without pausing"*.

---

## 2. The 2-Phase Execution State Machine

### Phase 1: Full Picture Brief (Zero Edits)
Before modifying files, running mutations, or initiating external actions:
1. **Extract Every Piece & Dependency:** Audit the actual codebase/config/environment so nothing is missed (no guessing).
2. **Order on the Shortest Critical Path (Zero-Rework Litmus):** Sequence steps so each step cleanly unlocks the next without backtracking, reconnecting, or redoing setup later.
   - *Rule:* Never schedule Step B before Step A if Step A's output changes Step B's configuration.
3. **Deliver the Brief:** Present a concise, zero-fluff bulleted map covering:
   - What is involved (exact inventory).
   - The dependency-ordered sequence (why this order prevents rework).
   - **Zero edits made yet**—wait for user alignment before starting Phase 2.

### Phase 2: Strict One-Chunk Execution (No Overwhelm)
Once the plan is approved:
1. **Single-Step Isolation:** Execute, verify, and report **only the immediate next step**.
2. **Prohibition on Premature Dumping:** Strictly forbid bundling unrequested future fixes, dumping 5 upcoming steps at once, or refactoring unrelated areas.
3. **Inline Human Handoffs (`musk-client-dm` Chain):** Whenever the active step requires messaging a client, teammate, or external stakeholder, automatically attach a concise, zero-fluff message inside a single 1-click copyable ` ```text ` code block tailored strictly to that step.
4. **Plain-English Clarity on Demand:** If the user asks what a step or bug means, translate it into everyday physical terms (via `feynman-intuitive-explainer`) before resuming.
5. **Gate Before Advancing:** After completing and verifying the active chunk, state only the **single immediate next step** and wait for confirmation.
