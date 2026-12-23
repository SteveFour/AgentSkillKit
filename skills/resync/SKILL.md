---
name: resync
description: >-
  Use ONLY when the user explicitly asks to resync, re-sync, catch the agent up
  on external edits/changes made outside the chat, or invokes "resync".
  Reconciles the agent's working memory and plans against actual current state
  on disk. Do NOT trigger automatically during routine coding, normal file
  reads, or thread recaps (use recap).
---

# Resync

Discard stale mental models from earlier turns and realign the agent's understanding with the actual ground truth of the workspace on disk.

## Core Rules

* **Strict read-only:** NEVER edit, write, revert, stage, unstage, stash, or overwrite any files during `resync`.
* **User edits are ground truth:** Treat all external changes (manual edits, commits, branch switches, deleted/renamed files, dependency changes) as intentional unless the user says otherwise. Never propose silently reverting them.
* **Verify before claiming:** Read the actual diffs or current files rather than guessing what changed from file names alone.

## Procedure

1. **Check user scope first:**
   * If the user pointed to specific files, modules, or changes (e.g., *"resync on the auth folder"*), inspect those first, then do a lightweight check of the rest of the workspace for related ripple effects.
2. **Inspect actual workspace state (adapt to environment):**
   * **Git workspace:**
     1. Run read-only state checks: `git status -sb` and `git log -n 10 --oneline` (to catch branch switches or new commits since the last turn).
     2. Inspect staged and unstaged summaries: `git diff --stat` and `git diff --cached --stat`.
     3. Read the actual diffs (`git diff`, `git diff --cached`, or `git show` for recent commits) and read newly added/untracked files relevant to the active task.
     4. *Large-diff safeguard:* If diffs are huge (e.g., lockfiles, generated code, or dozens of files), skip noisy generated/lock files, summarize by area, and inspect the highest-impact source files directly.
   * **Non-Git workspace:**
     1. List recently modified files in the active directory (excluding build/cache folders like `node_modules`, `.venv`, `dist`, `target`).
     2. Re-read key files previously discussed or planned in this thread to see their current contents.
3. **Reconcile reality against thread memory:**
   * Identify what was completed outside the chat.
   * Identify any prior agent assumptions, plans, line numbers, or design choices that are now outdated or contradicted.
   * Spot any subtle mismatches (e.g., renamed symbols, partial refactors, broken references, or new constraints) without fixing them yet.
4. **Report using the standardized format below**, then wait for confirmation before acting if the external changes alter the prior plan.

## Output Format

### Current Workspace State
* Branch / HEAD commit (or active working directory if non-Git) and clean/dirty summary.

### External Changes Detected
* Grouped, concise summary of what changed outside the chat, with file links or `path:line` pointers appropriate to the current UI.

### Assumptions & Plans Impacted
* **Already done:** Items from the prior plan that are now satisfied.
* **Invalidated / Shifted:** Earlier assumptions, designs, or next steps that no longer match disk state.
* **Watch-outs *(omit if none)*:** Potential conflicts, half-finished edits, or follow-up areas noticed.

### Proposed Next Step
* Concrete, updated plan aligned with the new state. If any conflict or ambiguity exists between the old plan and the new edits, ask the user before making changes.
