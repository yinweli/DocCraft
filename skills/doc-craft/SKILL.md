---
name: doc-craft
description: >
  Use when writing, revising, or restructuring Markdown documentation read by people
  or AI agents: READMEs, developer guides, operating instructions, the readability of
  design documents, research notes, and agent instruction files such as CLAUDE.md,
  AGENTS.md, role prompts, or workflow rules (撰寫、改寫、整理文件、README、說明、
  操作手冊、設計文件、研究文件、規則文件、CLAUDE.md、AGENTS.md).
  Not for deciding or approving specifications, code comments, or commit messages.
---

# DocCraft

Write documents their intended readers, people or AI agents, can act on: accurate, complete, concise, and easy to maintain.

Project instructions (`CLAUDE.md`, `AGENTS.md`, or equivalent) override these defaults where they differ.

## Writing Rules

- Language: when editing an existing document, keep its language. For a new document, follow the project's stated language convention, then the language of its existing documentation; if neither exists, use Traditional Chinese. Preserve established terminology.
- Write for the identified reader. When readers differ in background or purpose (for example owners and developers, or customers and implementers), give each its own document or clearly labeled section in that reader's terms. Customer- or owner-facing text states what the reader needs to know or do, not how the system implements it.
- Present the main rule or conclusion first, followed by conditions, exceptions, and follow-up actions.
- Put each independent condition or instruction in its own sentence or list item. Never embed a prohibition inside a sentence about something else.
- Use paragraphs for explanation, lists for rules, numbered steps for procedures, and tables only when comparisons or field mappings benefit from them. Keep table cells to short values or phrases; put multi-condition rules in a list below the table.
- Use one term per concept. When a stored value and its displayed label differ, state the mapping once.
- Name the actor (the user, the reviewer, the owner) instead of 我, 你, or 我們 whenever more than one party may read the document.
- Use brief examples when they clarify a rule; examples supplement rather than replace complete requirements. When the authoritative value lives elsewhere, mark example numbers as illustrative and link to the source instead of copying the value.
- Preserve necessary details and relationships. Do not oversimplify or fragment related content.

## Single Source of Truth

- Each rule, fact, value, and list has one owning document. Derived documents (READMEs, screen or UI documents, overviews, indexes) state only what they add, such as usage, presentation, or a one-line summary, and link to the owner.
- Before adding content, check whether an owning document already covers it; extend or link to that document instead of restating it.
- When a reader cannot follow links (for example an AI role instructed to read only its own file), repeat only the constraint it needs and name the owning document next to it, so later editors know what to keep in sync.
- Update indexes and lists of documents or tools in the same change that adds, removes, or renames an item.

## Living Documents and Snapshots

- Living documents (READMEs, guides, specifications, rule documents) describe the current state only. Leave out progress notes such as 尚未實作 or 分批完成, confirmation dates, change history, and finished plans; Git keeps the history. When work is done, rewrite the text as current fact or delete it.
- Snapshot documents (dated reports, research results, meeting records) are not revised afterward. Write a new dated document that states what changed. If a tool change would regenerate existing snapshots, ask before regenerating them.

## Markdown and Structure

- Put code, commands, identifiers, paths, and filenames in backticks; use fenced blocks for longer examples.
- Prefer meaningful sections in existing documents over redundant files, empty outlines, or extra indexes.
- Follow the project's current document names, link syntax, formatting, and generation conventions.
- Link to the most specific heading. Do not refer to sections by number alone in prose (「見 4.2 節」), because renumbering breaks such references silently.
- If a document is generated from another source, edit the source and update the output through the established process; do not directly edit generated output.

## Reading Scope

- Read the target document, the files it directly links to, and any files the user names.
- When revising a derived document, also read the owning document for each rule it mentions.
- Confirm stated facts at their source: commands, versions, and default values in the file that defines them (for example `package.json` or a config file); described behavior, such as paths, ordering, validation checks, UI text, API fields, and generated output, in the code or tool that implements it.
- When you rename, move, or delete a document, section, term, path, label, or enumerated value, search the repository for references, including plain-text mentions and non-Markdown files, and update them.
- For agent-facing documents, also read `references/agent-facing.md`. For research or reference material, also read `references/research.md`.

## Workflow

1. **Read:** Identify the intended readers, document purpose, and existing conventions within the reading scope.
2. **Structure:** Choose the simplest readable organization; keep related information together and give each rule one owner.
3. **Write or revise:** Improve clarity without silently changing requirements, meaning, or established terminology.
4. **Check:** Go through the checklist below, then run any documentation checks the project requires.
5. **Report:** Briefly state what changed, list corrections made against the implementation, and list only the checks that actually ran.

## Checklist

- The opening summary matches the body: same items, same terms.
- Each rule appears once in the document, and no restated copy elsewhere has drifted from its owner.
- Each concept uses one term; synonyms introduced by this change are searched and unified.
- Deleted or moved content leaves no dangling references in this or other documents, such as 如上所述 or a field explained only in removed text.
- Links you touched resolve, and the heading hierarchy is consistent.
- Table cells hold short values, not multi-condition rules.
- Living documents contain no progress notes or change history.

## Boundaries

- Do not invent technical facts, decisions, requirements, or missing context.
- When a document describing how the system currently works (README, guide, tool documentation) contradicts the implementation, correct the document to match the implementation and report each correction.
- When specifications or rules contradict each other, or the implementation may be the part that is wrong, flag the conflict; do not resolve specification authority or approve design decisions. That responsibility belongs to the project's specification-management process (`spec-keeper` when available).
- When the target is a specification, also follow `spec-keeper` when available. DocCraft changes expression only: keep `status` and other frontmatter unchanged, and leave changes in meaning to the specification process.
- Do not write personal identifying information, account details, credentials, or other secrets into version-controlled documents unless the project explicitly allows it for that location.
- Do not expand scope, restructure unrelated documents, or modify files when only analysis is requested.
