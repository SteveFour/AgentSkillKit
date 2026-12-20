---
name: second-opinion
description: >-
  Use ONLY when the user explicitly asks for a second opinion, fresh-context
  review, adversarial sanity check, or invokes "second-opinion". Spins up an
  isolated read-only subagent to strictly critique a plan, diff, document, or
  decision until both instances converge or escalate to the user. Do NOT
  trigger automatically during routine edits or simple Q&A.
---

# Second Opinion

Eliminate confirmation and sunk-cost bias by spinning up an isolated, fresh-context reviewer to rigorously stress-test a solution, plan, document, or code change until both instances converge—or escalate cleanly to the user as tiebreaker.

## Configuration Defaults & User Overrides

* **Reviewer type:** `research` subagent (strictly **read-only** sandbox—can read workspace files and run read-only inspection commands to verify claims against ground truth, cannot edit files). Only switch to `self` if the user explicitly asks the reviewer to run builds/tests or commands needing write/network access, and explicitly forbid file edits.
* **Model:** Default to `inherit` (fresh context with the current model). If the user explicitly requests a different model (e.g., `pro`, `flash`, `flash_lite`, or a specific model name), pass that model to `invoke_subagent`.
* **Round cap:** Default **max 3 critique rounds**. If the user specifies a different cap (e.g., *"1 quick round"*, *"up to 5 rounds"*), honor their override.

## Core Rules

* **Zero leading bias:** Never prime the reviewer to agree (no *"confirm this looks good"* or *"I prefer X"*). Present the raw problem, constraints, and artifact neutrally.
* **Ground-truth verification:** Instruct the reviewer to inspect the actual relevant files in the workspace rather than trusting summaries alone.
* **Honest engagement:** When the reviewer raises a valid flaw, revise the proposal—do not get defensive. When the reviewer misreads a requirement or file, push back with concrete file/requirement evidence.
* **Never loop on nits:** Only `Blocker` and `Major` findings continue the debate. `Nit`s are logged and never block convergence.

## Procedure

### 1. Prepare a Neutral Review Brief
Gather only what a fresh reviewer needs:
* **Problem & constraints:** What is being solved, hard requirements, non-goals.
* **Subject under review:** The concrete plan, architecture, decision, document, or exact file paths / git diff to inspect.
* **Accessible paths:** Prefer workspace-resident paths (or inline short excerpts) over files inside the parent conversation's `brain/` directory—a subagent's `read_file` may read them, but its shell sandbox cannot access another conversation's `brain/` mount.
* **No self-justifying sales pitch:** Keep framing strictly factual.

### 2. Launch the Fresh-Context Reviewer (Round 1)
Call `invoke_subagent` with:
* `TypeName`: `"research"` (unless user explicitly requested builds/tests or write/network commands)
* `Model`: `"inherit"` (or the user-specified model)
* `Role`: `"Adversarial Second-Opinion Reviewer"`
* `Prompt`: Include the neutral brief plus this exact review contract:
  1. Independently inspect the referenced workspace files/diffs to verify assumptions against actual code/sources.
  2. Act strictly as an adversarial reviewer: look for correctness bugs, flawed assumptions, missing edge cases, hidden coupling, security/data risks, scope creep, clearly simpler alternatives, and factual, citation, or cross-document inconsistencies when reviewing docs/specs.
  3. Classify every finding strictly as:
     * **`Blocker`**: Correctness/factual error, broken contract, data/security risk, or fatal design flaw.
     * **`Major`**: Significant edge case, maintainability trap, missing requirement, or clearly better/simpler architecture.
     * **`Nit`**: Minor naming/style preference (informational only).
  4. Cite concrete file paths/lines or requirement gaps for each `Blocker`/`Major`.
  5. End with an explicit verdict: **`APPROVED`** (zero `Blocker`/`Major`) or **`CHANGES_REQUESTED`**.

Stop calling tools and wait for the subagent's reply.

### 3. Evaluate & Debate Loop (Up to Round Cap)
When the reviewer responds:
* **If `APPROVED` (or zero `Blocker`/`Major` findings):** Convergence reached—proceed to **Step 4 (Converged)**.
* **If `CHANGES_REQUESTED` and rounds remaining:**
  1. Critically verify each `Blocker`/`Major` finding against the codebase and user requirements.
  2. Accept valid findings and update the proposal/plan; for disagreements, prepare concise, evidence-backed counterpoints. **Mutation boundary:** If the user asked for a read-only review/audit of existing files, converge on an agreed fix list first and do **not** edit workspace files until the user confirms; only apply edits on disk before re-verification when the user explicitly asked to review and fix (or when refining a draft you are actively authoring).
  3. Send the updated proposal and point-by-point response to the **same reviewer** using `send_message` (using its `conversationId`), asking it to re-verify only the unresolved `Blocker`/`Major` items and return `APPROVED` or `CHANGES_REQUESTED`.
  4. Repeat until `APPROVED` or the round cap is reached.
* **If still `CHANGES_REQUESTED` at the round cap:** Proceed to **Step 4 (Escalation)**.

### 4. Report to the User

#### Case A — Converged
Present:
* **Agreed Solution:** Clear, actionable final answer or revised plan.
* **What Changed from Review:** Brief bullets of key flaws caught or improvements made across rounds (and any `Nit`s worth surfacing).

#### Case B — Deadlocked at Round Cap (Human-as-Third-Person Escalation)
* **Keep the reviewer subagent alive (do NOT kill it)** so it retains full debate context at zero idle cost.
* Scale explanation depth to the complexity of the disagreement—concise when the trade-off is simple, or with sufficient background context when the user needs to catch up on the underlying argument and codebase evidence.
* Cover:
  1. **What Both Sides Agree On** (settled parts).
  2. **The Unresolved Split:** Position A (primary) vs. Position B (reviewer), including the strongest concrete evidence and trade-offs for each.
  3. **What Input Would Settle It:** Ask for either a final pick or a guiding hint/constraint.

### 5. Third-Person Nudge Continuation *(after Escalation)*
If the user replies with a **hint, preference, or partial opinion** rather than locking in a final decision:
* Relay the user's input to the **same existing reviewer subagent** via `send_message` for **1 additional resolution round** (one back-and-forth exchange per user nudge) to test whether both instances now converge under the new constraint.
* Report the result back to the user (either **Converged** or the narrowed remaining trade-off).
