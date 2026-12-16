---
name: phase-preflight-brief
description: >-
  Universal pre-flight architectural scoping and technical alignment brief for ANY phase, sub-phase, module, or feature across ANY software system. Delivers an ultra-dense, decision-grade briefing covering: (1) Tech Stack & zero-bloat engineering rationale, (2) What's IN (non-negotiable MVP capabilities & verified persistence), (3) What's OUT (ruthlessly cut traps, premature scaling, battery/cloud leeches with ruthless ROI reasons), (4) Sub-Phases & dependency-ordered sequence (Movement First, Casing Second), and (5) Immediate First Step & go/no-go verification gate. Trigger whenever asked "what are we using to build", "whats in whats out", "phase preflight", "tech stack and sub phases", "scope this phase", "pre-flight check", "before we build", "what's the plan for", "break down phase", "preflight brief", or before diving into implementation of a major phase.
---

# Phase Pre-Flight Brief (The Scoping & Alignment Standard)

## Core Philosophy
Never write a single line of production code or launch into a major sub-phase blindly. Before building, the architect and the commander must align on the exact physical boundaries: what tools are chosen and why, what is strictly inside the live transaction loop, what is ruthlessly kicked out of the door to prevent scope bloat, and what sequence guarantees zero rework.

---

## The 5-Point Pre-Flight Alignment Protocol

Whenever triggered, structure the briefing through this exact 5-section sequence (Musk 10/10 signal-to-noise ratio: zero conversational filler, zero corporate scaffolding, 100% technical and physical reality):

### 1. Tech Stack & Engineering Rationale
A compact markdown table mapping every architectural layer to its chosen technology and direct physical/hardware justification:
* **Layer**: Network, Persistence, Compute, Interface, or OS hook.
* **Technology**: Specific language, framework, library, or protocol (strictly prioritizing zero-bloat standard library or battle-tested primitives).
* **Engineering Rationale**: Ground-truth justification (wire speed, memory budget, battery drain, latency threshold, or dependency minimization). Strictly ban "because it is popular" or "industry standard".

### ✅ 2. What's IN (Phase Scope & Non-Negotiable Invariants)
A bulleted checklist of capabilities that MUST be physically functional and verified before declaring the phase complete:
* Physical screen/operator journey capability (what the user or device can physically do).
* Persistence and downstream integration invariant (exact state stored, tables mutated, or events emitted).
* Performance and latency SLA (e.g. sub-20ms, 60MB/s wire speed, <25MB RAM).

### ✂️ 3. What's OUT (Ruthlessly Cut & Anti-Scope Creep)
A bulleted list of plausible-sounding features, abstractions, or "best practices" that are strictly prohibited in this phase, paired with ruthless ROI reasons:
* The 3-Test Reality Filter check (Thumb/Screen Test, Combinatorial Trap, Strict Sequence Litmus).
* Cloud/SaaS leeches, premature multi-device abstractions, speculative scaling, or non-MVP configuration menus.
* Explicit rationale for why building this now hurts latency, speed, or velocity.

### 4. Sub-Phases & Dependency-Ordered Sequence
A Mermaid sequence/flow diagram and collapsed milestone list enforcing **"Movement First, Casing Second"**:
* **The Anti-Rewrite & Collapse Rule**: Never pad sub-phases to fulfill an arbitrary checklist. If 2 or 3 tightly-coupled slices cover the full physical loop, strictly forbid inflating into 4 or 5.
* **Inline Ingress & Gatekeepers on Day 1**: If a safety check, disk quota, or validation guard is $< 20$ lines of code, it MUST be baked directly into the primary engine/listener in Slice 1. Strictly forbid elevating tiny conditional checks into standalone downstream "phases" that force rewriting earlier files.
* **Unified Single-Port Multiplexing**: If two services or channels share the same host/daemon (e.g. file transit and clipboard sync), strictly forbid assigning separate network ports. Multiplex onto a single unified listener to avoid duplicate firewall holes, multiple socket lifecycles, and redundant client code.
* **Hardware Reality & Anti-Ghost Protocol**: Reject transport or discovery mechanisms known to be silently dropped or filtered by target hardware (e.g. UDP multicast over battery-saving mobile Wi-Fi hotspots) in favor of deterministic OS routing primitives (e.g. Default Gateway).

### 🚦 5. Immediate First Step (Go/No-Go Verification Gate)
The single physical command, terminal script, or minimal test slice to run *first* before authoring feature code. Verifies hardware, ports, network connectivity, or database schemas in the real world.

---

## Strict Rules & Execution Guardrails
1. **The Downstream Rewrite Litmus Test (Mandatory Self-Audit)**: Before presenting ANY pre-flight roadmap, the agent MUST run this test:
   *"Does any downstream sub-phase require reopening, modifying, or rewriting a file created in an earlier sub-phase solely to add an ingress check, a port, or an inline guardrail?"*
   If YES, you MUST merge them immediately before outputting. Zero artificial multi-phase churn.
2. **Prior-Art & Zero Hand-Waving**: State exact network ports, wire speeds, memory limits, and standard library primitives.
3. **Ruthless Negative Scoping**: The "What's OUT" section is as important as "What's IN". Actively protect the project against out-of-sequence scope creep.
