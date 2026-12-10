# Agent-Facing Documents

Apply these rules in addition to `SKILL.md` when an AI agent is a reader: `CLAUDE.md`, `AGENTS.md`, skills, role prompts, and workflow or method documents that an agent is told to read.

## Opening

- State in the first lines who reads the document and for what task. If a person and an agent both read it, say so and name each party explicitly.
- List what the role may read and write, and anything it must not read or change.

## Instructions

- Put each prohibition in its own list item.
- Make conditions observable: numbers, file existence, named states, or explicit user phrases, not judgments such as 重要時 or 必要時.
- State the inputs, the outputs (path and format), and when to stop, ask, or hand back.
- Give an output template when the output will be parsed by a program or checked by a reviewer.
- Write headings, field names, and file names that a program parses exactly as the parser expects; mark them as fixed and name the parser, for example `render.py`.
- Add a one-line reason to a rule whose purpose is not obvious, so the agent can apply it to cases the rule does not list.
- Take every condition, criterion, permission, actor, and reason from the source document, the code, or the user. When one is missing or vague, keep the original wording, mark it `待確認` in place, and list it in your report. Do not supply your own, even when the rules above ask for it.

## Placement

- Keep agent procedures (how to review, how to verify, which tool to run) in agent instruction files or workflow documents, not inside human-facing design documents.
- When a project has both `CLAUDE.md` and `AGENTS.md`, keep the content in one file and make the other a pointer to it.
- Repeat content across role files only under the Single Source of Truth exception in `SKILL.md`: the repeated constraint names its owning document.
