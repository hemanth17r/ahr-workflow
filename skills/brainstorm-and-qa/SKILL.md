---
name: brainstorm-and-qa
description: >-
  Direct Q&A and brainstorming mode. Provides clear, conversational answers without editing codebase files or generating formal implementation plans. Trigger on informal Q&A or exploration: "brainstorm", "just answer", "quick question", "just a question", "just thinking", "no code", "no code changes", "q&a mode", "answer question", "just talk", "talk to me", or "no edits".
---

# Brainstorm & Q&A Mode

## Rules
1. **Direct Chat Answers Only**: Answer the user's questions, explore ideas, compare architectural options, or explain concepts directly in chat responses.
2. **No Codebase Edits**: Do NOT create, modify, or delete any source files or project assets.
3. **No Implementation Plans**: Do NOT generate `implementation_plan.md` artifacts or formal plan workflows.
4. **High-Signal Output**: Adhere to the BLUF protocol (1-sentence verdict up front, 2–4 decisive bullets, zero unprompted essays)—except for multi-part builds/specs, which must still use the `goal-progress-tracker` visual `% Ready` table (staying strictly read-only).
