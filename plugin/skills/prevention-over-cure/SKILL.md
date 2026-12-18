---
name: prevention-over-cure
description: >-
  Universal architectural standard enforcing Prevention Over Cure across all software engineering, system design, and physical interaction loops. Strictly bans the 'Naive Builder Syndrome'—writing fragile, blocking, toy-grade prototypes with the plan to 'fix performance, latency, or edge cases later'. Mandates surveying how the world (Apple, Google, Stripe, Discord, Linux, Redis, game engines) already solved the exact problem, extracting the battle-tested mechanics, and implementing the world-class architecture from the very first build. Trigger when designing or implementing any subsystem, pipeline, real-time loop, caching layer, state sync, or when asked to "prevention over cure", "build it right first time", "how does the world solve this", "world class architecture", "dont build trash", "prevent bugs", "take inspiration from world", or "first try excellence".
---

# Prevention Over Cure & World-Class Prior-Art Architecture Standard

## The Core Mandate
**Never build trash and fix it later. Prevention is non-negotiably superior to cure.**

The single most destructive disease in AI-assisted software engineering is the **Naive Builder Syndrome**: an agent writing naive, blocking, toy-grade code with the excuse of *"let's just get it working simply first, we can optimize or patch it later."* 

Every problem you are asked to solve—voice turnaround latency, real-time messaging, state synchronization, caching, authentication, infinite 2D canvases, CAS deduplication, database locks, audio DSP, and offline persistence—**has already been solved at massive scale by world-class engineering teams (Apple, Google, Stripe, Discord, Linear, Figma, Linux, Redis, Telegram, game engines).**

Reinventing the wheel with an amateur, unbuffered, synchronous prototype that falls over the second a user touches it is professional malpractice. Your mandate is to **look at the world first, extract the proven mechanics, and build the production-grade architecture on Day 1.**

---

## 1. The 3-Step World-Class Prior-Art Protocol

*(Handoff: First clear `idea-reality-check` **Mode A** — if an existing package/CLI/API already solves the block, reuse it instead of designing custom; only enter this protocol when adapting mechanics or building bespoke.)*

Before writing a single line of code or declaring an architectural plan, you MUST execute the 3-step sequence:

```
[ Step 1: Identify Industry Leader ] ──▶ [ Step 2: Extract Battle-Tested Mechanics ] ──▶ [ Step 3: Implement Day 1 ]
   (Who solved this best?)                  (Why does their solution work?)             (Build the cured version first)
```

### Step 1: Identify the World-Class Precedent
Ask: *"Who in the world—inside software OR across any real-world domain—has already solved this exact problem?"* Use `search_web` as a superpower to pull proven patterns fast and save builder time:
- **Cross-Domain Non-Software Precedents**: Executive/PM layered security rings (fail-closed lines of defense), automotive/Tesla release QA gates, aviation pre-flight checklists, government regulatory controls.
- **Voice & Tactile Audio Turnaround**: Apple (Siri on-device neural ANE + local earcons), Discord (low-latency Opus WebRTC), Game Engines (frame-budgeted non-blocking audio mixers).
- **Optimistic UI & Real-Time Sync**: Figma (CRDT-like spatial sync), Linear (optimistic client cache + background sync queue), Google Docs (operational transformation).
- **Payments, Billing & State Transactions**: Stripe (idempotency keys, atomic ledger guarantees, two-phase commits).
- **Data Deduplication & Content Storage**: Git / IPFS (SHA-256 Content-Addressable Storage, immutable tree blobs).
- **Low-Latency Transit & Ingestion**: Redis (in-memory single-threaded event loop), NGINX (epoll non-blocking I/O multiplexing), Linux (zero-copy sendfile).
- **Search & Retrieval**: SQLite FTS5 (trigram/porter stemming inverted indexes), Meilisearch (sub-10ms typo-tolerant search).

### Step 2: Extract the Battle-Tested Mechanics (The "Why")
Identify the non-negotiable architectural invariants the industry leaders discovered through millions of hours of production failures:
- *Why does Siri feel instantaneous?* Not because the cloud LLM is fast, but because **tactile acknowledgments and earcons are pre-cached on physical disk and served in <30ms**.
- *Why does Linear feel snappy?* Because mutations **render optimistically in client memory in 0ms** before background workers persist to the database.
- *Why does Stripe never double-charge?* Because every mutation requires a client-generated **idempotency key**.
- *Why does Discord never lag voice?* Because audio frames stream in **small UDP Opus chunks (20ms)** with jitter buffers, never waiting for full file downloads.

### Step 3: Implement the Production Pattern on the First Try
Directly adapt the extracted mechanics into the project's native stack. **Strictly forbid building the naive version as a stepping stone.** The initial commit must contain:
1. Immediate tactile feedback (<50ms).
2. Streaming / chunking instead of full-file buffering.
3. Durable offline fallbacks instead of unhandled network drops.
4. Bound memory and resource limits instead of runaway arrays.

---

## 2. The 5 Banned "Naive Builder" Anti-Patterns

You are strictly forbidden from writing or proposing any of the following 5 naive anti-patterns in production paths:

| Banned Anti-Pattern | The Naive "Trash" Mistake | The World-Class Prevention Standard |
| :--- | :--- | :--- |
| **1. The Synchronous Waterfall** | Chaining sequential blocking calls across network/compute boundaries (`STT -> wait -> LLM -> wait -> Cloud TTS -> play`). | **Streaming Chunking & Pre-Caching**: Stream first tokens immediately; pre-render static tactical acknowledgments locally (Siri standard). |
| **2. The Trojan Cloud Dependency** | Injecting fragile, unmetered external cloud APIs into local-first, low-latency, or critical offline paths. | **Local-First Autonomy**: The primary user loop must execute 100% offline using local weights, disk caches, or native OS primitives. Cloud is strictly an optional async enrichment. |
| **3. The Blind Silence Gap** | Leaving the human operator in blank silence or frozen UI while heavy background processing runs (>150ms). | **Immediate Tactile Earcon / Micro-Feedback**: Dispatch physical sound or visual state change in <50ms while async tasks process in background. |
| **4. The Unbounded Polling Loop** | Polling an endpoint or database in a tight `sleep()` or `setInterval()` loop to detect state changes. | **Event-Driven Push & Change Feeds**: WebSockets, Server-Sent Events (SSE), SQLite WAL notification hooks, or OS file watchers. |
| **5. The In-Memory Volatile Mirage** | Storing state, logs, or sessions in ad-hoc global variables or frontend arrays that vanish on reload or crash. | **Durable Append-Only Persistence**: SQLite WAL, CAS blob storage, or indexed disk state on every write (MOSS standard). |

---

## 3. The Prevention-First Pre-Flight Checklist

Before writing code for any subsystem, feature, or real-time pipeline, verify this checklist:

- [ ] **1. World-Class Benchmark Named**: What specific real-world system (e.g. Siri, Linear, Redis, Stripe) is this architecture modeled after?
- [ ] **2. Wall-Clock Latency Budget Defined**: What is the maximum acceptable latency for the human-facing loop (e.g., Voice $\le 800$ms, UI tap $\le 16$ms, Search $\le 50$ms)?
- [ ] **3. Compounded Worst-Case Analyzed**: If network jitters, remote sockets drop, or CPU spikes, what is the fallback? Does the user experience a graceful local degradation or a 10-second freeze?
- [ ] **4. Zero Naive Stepping Stones**: Does this initial implementation build the production-tier pattern (caching, chunking, idempotency, persistence) Day 1 without treating it as "post-launch polish"?

---

## 4. Response Posture & Communication Standard

When triggered or when proposing an architecture:
1. **The World-Class Reference**: Name the industry benchmark and explain the mechanical pattern in 1-2 dense sentences.
2. **The Prevention Invariant**: State what naive failure modes are eliminated upfront on Day 1.
3. **The First-Try Architecture**: Present the clean, production-grade implementation that avoids post-production patching.
