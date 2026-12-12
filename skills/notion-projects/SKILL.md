---
name: notion-projects
description: Maintain project pages in the user's Notion projects database. Use for substantial or explicitly tracked software and research work, especially when recording project state, milestone decisions, or reusable notes.
---

# Notion project documentation

Use Notion as the project's readable home. The project name is the top-level database page, and that page's body is the project home; optional note pages sit directly beneath it.

## Personal setup

Projects database: `[add your Notion projects link here]`

If the link is still a placeholder, ask the user to fill it in before using this workflow. Do not guess a personal workspace link.

## When to create or update a project record

- Always look up an existing project or task before creating one. Reuse it when the goal matches.
- Track work the user explicitly asks to track, or work that is important, expected to take multiple stages or sessions, or has continued for about ten conversational turns with more work ahead.
- Keep short questions and small, finished edits in the conversation; do not create a Notion task for every code change.
- Use the current database schema and explicitly set required properties when creating records. Do not assume a template fills properties for API-created pages.

## Project page

Keep the page concise and useful to someone who has not seen the agent conversation. At the top, include a small table with the task source and relevant location details, such as machine, project path, repository, and branch. Omit unknown or irrelevant rows.

The database page itself is the project home; do not create another page for the home. Its body contains the current overview and the milestone log. Keep the current state easy to find: why the project exists, the problem it addresses, its goal, what has been decided and why, what is true now, and the next step. Use only the parts that fit the project.

Write milestones in reverse chronological order, newest first. Each entry should say when it happened and what changed or was learned. Include the reason for a significant choice when it helps explain today's state. Keep operational traces, chat transcripts, and routine implementation details out of the log.

Show the page structure as a compact tree in the project body, linking any child pages that exist:

```text
Project name (this page: current overview and milestones)
├── Note: [topic]
└── Note: [topic]
```

List only real pages; omit example or empty branches. Every note page is a direct child of the project page. Do not add a folder page or deeper levels.

## Notes

Keep the number of pages small because each new page asks the user to spend time opening and reading it. By default, add progress and one-off decisions to the project body or an existing note. Create a child note only when the topic has enough substance to stand on its own, is likely to be looked up or reused independently, and would make the project body or an existing note harder to scan if added there. If unsure, keep it in the existing page.

A long page about one coherent topic can stay together; length alone is not a reason to split it. Create another page of the same kind only for a distinct topic or body of work with its own question and useful conclusion, when combining it with the existing page would make either topic harder to find or follow. A note can be a research note, implementation note, or blog draft; these are all notes, not separate workflows. Link each note from the project body and keep it directly beneath the project page. Do not create nested notes.

Write for a reader who only has the Notion page. Start with the situation and question the note answers. State the background the reader needs and the concepts they are expected to know; explain unfamiliar terms when they first matter. If no special background is needed, say so. Do not rely on chat history, local paths, or unexplained project shorthand.

Use the format that makes the content easiest to understand:

- Use paragraphs for context, reasoning, trade-offs, and conclusions.
- Use a table for comparable choices, experimental settings, measurements, or results.
- Use a short list for parallel items and a diagram for relationships or flows when it makes them clearer.

Let the project determine the note's sections. A research note may cover the question, prior work, hypothesis, method, benchmark or data, results, and conclusion when relevant. A development note may cover the feature's purpose, options considered, chosen approach, implementation, and verification. Do not force research sections onto software work or software sections onto research.

Record useful knowledge proactively when it can answer a concrete future question. Keep a one-project-only explanation in the project log; make a separate note when it can stand alone or be reused. Distinguish measured results from interpretation, and include evidence or links when available.

## Updating safely

Update the project page at meaningful checkpoints: a major decision, completed stage, blocker, change in project status, or handoff. Reread the existing page before editing and preserve other contributors' content. In a session with sub-agents, the main agent collects their findings and updates Notion once. Follow the active agent's shared task-handoff instructions for status fields, offline drafts, and connection failures.
