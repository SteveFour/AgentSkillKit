---
name: handoff
description: >-
  Use ONLY when the user explicitly asks for a handoff, handover, to pass or
  offload work to a new chat thread, or invokes "handoff". Creates a dense,
  verified, agent-ready briefing file so a fresh thread can execute accurately
  while keeping the current chat uncluttered. Do NOT use for human catch-ups
  (use recap), external edit syncs (use resync), or routine progress updates.
---

# Handoff

Package verified session state into a clean, agent-ready transfer file so a fresh chat thread can immediately continue work—either by taking over the whole thread or by taking an offloaded sub-task while this chat stays on topic.

## Core Rules

* **File-first (protect current chat context):** Write the handoff packet to an external file by default so the current thread stays concise and uncluttered. Only print the full handoff inline in chat if the user explicitly asks for *"in chat"*.
* **Never dirty git:** Write the handoff file outside the project's tracked tree (artifact directory or OS temp directory), never inside the repo unless the user explicitly asks.
* **Verify before writing:** Check actual workspace/git state on disk (`git status -sb`, recent changes, key file paths) instead of trusting stale chat memory.
* **Pointer-based, not code dumps:** Target ~400–1,000 words. Reference exact file paths and line ranges (`path#L10-L45`) rather than pasting large code blocks.
* **Redact secrets:** Strip API keys, tokens, passwords, cookies, private URLs, and raw `.env` values before writing.

## Procedure

1. **Determine handoff mode** (infer from the user's request; if genuinely unclear, ask one short question):
   * **Full Thread Transfer:** Retiring/resetting this chat and passing all remaining work to a fresh thread.
   * **Scoped Offload / Fork:** Offloading a specific sub-task, bug, or side quest to a separate chat while *this* chat continues its primary topic. Explicitly define ownership boundaries so the two threads do not conflict on the same files.
2. **Verify ground truth (read-only):**
   * If in a workspace, run a lightweight check (`git status -sb` / branch / HEAD if Git, or verify key files exist) so every file path, line range, and status claim in the handoff is accurate right now.
3. **Write the handoff file** using the standardized packet structure below:
   * **Same-harness artifact/session directory (e.g., Antigravity):** Write to `<artifact-dir>/handoff-<short-slug>.md` (when running in Antigravity, set `UserFacing: true`, `RequestFeedback: false`).
   * **Cross-harness or general fallback:** Write to `$TMPDIR/agent-handoffs/handoff-<short-slug>.md` (or `%TEMP%/agent-handoffs/handoff-<short-slug>.md` on Windows), or a user-specified path outside the git tree. Prefer this shared temp path whenever handing off **between different harnesses** (e.g., Claude Code ↔ Codex in T3 Code) so the receiving agent's sandbox can read it.
   * **Explicit inline override:** If the user explicitly asked for the handoff *"in chat"*, output it inside a 4-backtick ` ````markdown ` fence so nested code blocks copy cleanly.
4. **Keep the current chat reply minimal (anti-bloat rule):**
   * Do **NOT** repeat or re-summarize the contents of the handoff file in the current chat.
   * Reply with ONLY:
     1. A link or path reference to the handoff file (formatted for the current UI).
     2. A 1–3 line ready-to-paste **Kickoff Prompt** for the new chat (pointing to the exact absolute path).
     3. *(Scoped Offload only)* One line confirming what was offloaded vs. what stays in this thread.

## Handoff File Template

```markdown
# Handoff: <Short Descriptive Title>

- **Mode:** Full Thread Transfer | Scoped Offload (parent thread remains active)
- **Workspace:** `<absolute workspace path>`
- **Git State:** `<branch> @ <short-sha> (clean | dirty summary)` *(or N/A if non-Git)*
- **Created:** `<YYYY-MM-DD HH:MM>`

## Objective & Definition of Done
- **Goal:** <1–2 sentences>
- **Done when:** <concrete verifiable exit criteria>

## Scope Boundaries *(required for Scoped Offload; omit if Full Transfer)*
- **This new thread owns:** <exact sub-task / files>
- **Parent thread retains (do NOT touch):** <files / areas remaining in parent chat>

## Verified Current State
- <What is already complete and verified on disk>
- <What is currently broken, partial, or pending>

## Key Decisions & Rejected Paths
- **Decided:** <important design/workflow choices and why>
- **Rejected / Dead Ends:** <approaches tried or ruled out so the next agent does not repeat them>

## Relevant Files & Anchors
- `<absolute-or-repo-path>#L<start>-L<end>` — <1-line role>

## Concrete Next Steps
1. <Immediate first action>
2. <Subsequent steps in order>

## Verification & Constraints
- **Verify with:** `<exact test / build / lint commands or checks>`
- **Constraints / User Preferences:** <style rules, guardrails, non-obvious gotchas>
```

## Current Chat Reply Format (File Mode)

Handoff saved to `<absolute/path/to/handoff-<slug>.md>` *(use a clickable link where the current UI supports it)*.
*(If Scoped Offload:)* Offloaded `<sub-task>` — this thread stays focused on `<main topic>`.

**Paste into the new chat:**
```text
Read "<absolute/path/to/handoff-<slug>.md>" and pick up from Concrete Next Steps. Verify current workspace state before editing.
```
