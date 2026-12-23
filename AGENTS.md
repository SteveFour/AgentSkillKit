# AgentSkillKit

This repository holds reusable, cross-harness **Agent Skills** (`skills/<name>/SKILL.md`) and authoring standards designed for everyday workflows across workspaces.

## Rules for Working in This Repository

1. **Read the authoring guide first:** Before creating or modifying any skill, read [docs/skill-authoring-guide.md](./docs/skill-authoring-guide.md) and follow its frontmatter, triggering, and structural conventions.
2. **Keep skills loose and modular:** Place each skill in `skills/<skill-name>/SKILL.md` (lowercase, hyphenated). Put bulky templates, rubrics, or helper scripts in optional `references/`, `resources/`, or `scripts/` subdirectories.
3. **Use guarded explicit-intent triggering:** Meta-workflow skills should only fire on explicit user intent (natural language phrases or skill name) with clear negative boundaries in `description` to prevent accidental mid-task triggers.
4. **Stay lean and adaptable:** Focus `SKILL.md` on protocol, guardrails, edge cases, and output contracts. Avoid bloated prose, hardcoded repo paths, or teaching the model basics it already knows.
5. **Preserve ground truth:** Skills that inspect or summarize workspace state must verify reality against disk/git rather than trusting stale chat memory, and must never silently modify or revert user edits.
