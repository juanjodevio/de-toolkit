---
name: create-skill
description: Design and implement reusable AI-agent skills with clear triggers, lean instructions, and optional scripts/references/assets. Use when asked to create a new skill, improve an existing skill, or structure workflows for AI tooling such as skills, rules, and MCP-oriented procedures.
---

# Create Skill

## Define the target behavior

- Extract the concrete outcomes the skill must deliver.
- List 3-6 user utterances that should trigger the skill.
- Convert the utterances into explicit scope boundaries (in-scope / out-of-scope).

## Define the input contract

- Capture required inputs before implementation:
  - Skill name (kebab-case).
  - Primary goal and supported tasks.
  - Trigger examples (what users will say).
- Capture optional inputs when available:
  - Required resources (`scripts/`, `references/`, `assets/`).
  - Constraints (style rules, policy limits, execution environment).
  - Example prompts and expected quality bar.
- If required inputs are missing, request them or state clear assumptions.

## Design for progressive disclosure

- Keep this file focused on workflow and decision rules.
- Move heavy details into `references/` and load only when needed.
- Add `scripts/` only for deterministic, repeated operations.
- Add `assets/` only for templates or output artifacts that are reused.

## Build the skill package

1. Create the folder `<skill-name>/` using lowercase letters, digits, and hyphens.
2. Add `SKILL.md` with valid frontmatter (`name`, `description` only).
3. Add the agent metadata file required by the target tooling (for example, `agents/openai.yaml`) with:
   - `display_name`
   - `short_description`
   - `default_prompt`
4. Create only the resource directories that are truly needed.

## Author trigger-strong metadata

- Write the `description` as the trigger surface.
- Include both capability and usage contexts in one concise paragraph.
- Prefer explicit verbs: create, refactor, validate, migrate, orchestrate.

## Write execution guidance

- Use imperative instructions.
- Prefer checklists and short procedures over long prose.
- Include hard constraints (naming, file structure, validation) near the relevant step.
- Reference exact files to inspect or edit.

## Validation checklist

- Confirm frontmatter exists and uses only required fields.
- Confirm skill name matches folder name.
- Confirm body instructions are actionable and non-redundant.
- Confirm optional resources are minimal and purposeful.
- Confirm example prompts align with trigger description.

## Update workflow for existing skills

1. Read current `SKILL.md` and the existing agent metadata file.
2. Identify drift between intended triggers and current metadata.
3. Tighten descriptions, remove duplicated explanations, and move bulky details to `references/`.
4. Re-run validation checks and summarize behavior changes.

## Output contract

When finishing work, report:

- Created/updated files.
- Trigger phrase examples supported.
- Validation checks run.
- Follow-up improvements to consider after first real usage.
- Any assumptions made about missing inputs.
