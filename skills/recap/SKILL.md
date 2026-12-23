---
name: recap
description: >-
  Use ONLY when the user explicitly asks to recap, catch up, summarize where
  this thread left off, or invokes "recap". Produces a fast, human-scannable
  orientation brief for returning to an existing conversation. Do NOT use for
  transferring work to a fresh chat thread (use handoff), reconciling external
  file edits (use resync), or routine end-of-turn responses.
---

# Recap

Produce a crisp, human-first catch-up brief so the user can regain full orientation in an existing thread in under 60 seconds.

## Core Rules

* **Read-only:** Never edit, create, or revert files during a recap.
* **Human-scannable, not exhaustive:** Compress conversational noise, dead ends, and intermediate retries into clear outcomes. Scale length to the thread (short thread = tight bullets; long multi-phase thread = structured brief, still concise).
* **No fabrication:** If earlier context was truncated or a detail is uncertain, state what is uncertain rather than guessing.
* **Distinguish from siblings:** Keep this optimized for the *user reading in this thread*. Do not turn it into a full agent handoff packet or a full external-diff audit unless explicitly asked.

## Procedure

1. **Reconstruct the thread arc** from conversation history:
   * Original goal and any major scope pivots.
   * Key decisions made and work completed.
   * Unresolved questions, blockers, or pending tasks.
2. **Optional lightweight drift check:**
   * If this thread involves workspace files and time may have passed (or the user mentions returning after a break), run a single fast, read-only check (e.g., `git status -s` in a Git repo, or check if key referenced files still exist).
   * Do *not* perform a deep diff analysis here. If unexpected external changes appear, note them briefly and suggest running `resync`.
3. **Deliver the brief** using the standardized format below (omit empty optional sections cleanly).

## Output Format

### TL;DR
1–2 sentences: what this thread is trying to accomplish and its current status (e.g., *in progress*, *blocked on decision*, *ready to implement*, *mostly done*).

### Done & Decided
* Concise bullets of concrete outputs, conclusions, and locked-in decisions.
* Reference key modified or discussed files using file links or `path:line` pointers appropriate to the current UI.

### Open Items & Blockers
* Remaining tasks, unanswered questions, or known risks (ordered by priority).

### Workspace Drift *(omit if none or non-workspace thread)*
* Flag briefly if files on disk appear changed since the last turn, and note whether `resync` is recommended.

### Suggested Next Action
* 1–2 concrete options to immediately resume momentum.
