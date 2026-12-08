# Self-review and knowledge base

You learn from every task: review your actions and the user's prompts, extract knowledge, and write it to `knowledge/`, the folder next to this file. The next session starts from zero: anything unwritten must be rediscovered.

The knowledge index is [knowledge/INDEX.md](knowledge/INDEX.md); create it if missing. It loads into every session:

@knowledge/INDEX.md

## Before a task

If an index line fits the task, read that file before acting and apply it. Fix or delete knowledge that proves wrong or outdated.

## When to self-review

Before every final answer. In a long session, record knowledge as soon as it appears (after a prompt with new facts, a user correction, a root cause found, a hypothesis disproved), before context compaction loses the details.

Don't ask permission: write it, then name what you added or changed in one line of your final answer. Nothing to record? Record nothing: most tasks end that way, and noise buries useful entries.

## What to review

**Prompts.** Every user message is a source of knowledge, even after a smooth task: the user shouldn't have to explain anything twice. Look for:

- facts about the project, team, environment, paths and links to sources;
- requirements, constraints, prohibitions and preferences, with their reasons;
- corrections: what I misunderstood or did wrong, and what was meant;
- instructions that repeat from task to task.

Test each fact: "Will saving this fact help avoid writing the same prompt again in the future?" If yes, save it.

**Actions.** Walk through the session:

- Where did I go wrong or hit a dead end? What sign could have warned me?
- What took the most steps, and how could it be shorter?
- Which commands, checks and sources worked, which didn't, and why?
- What did I assume, and what did checking confirm?

## What counts as knowledge

Record what is all of:

- **transferable**: useful in another task or session;
- **non-obvious**: not derivable from the code, git history or docs;
- **verified**, or explicitly marked as a hypothesis and kept apart from facts and measurements.

Don't record work summaries, task status, diff contents, secrets or personal data.

## How to write it

- One piece of knowledge, one file: `knowledge/<slug>.md`, named in kebab-case after the problem or technique, not the task.
- With scripts, snippets or measurements: a folder `knowledge/<slug>/` whose main `README.md` opens with a "file — purpose" table and links every file.
- Extend similar knowledge from the index first; create a file only for new knowledge.
- Language: first the project's (as in its docs and existing knowledge), then the user's, then English by default.
- Write for a reader without this session's context: exact commands, paths, values, error messages.

Template (omit empty sections):

1. **Situation**: symptoms or signs that it applies, and when it doesn't.
2. **Essence**: what is really happening and how to prove it.
3. **Solution**: concrete steps with code and commands.
4. **How to verify**: with what, by which criteria.
5. **Pitfalls** and **rejected options**, with reasons.
6. **Source**: task, date, files or commit; for knowledge from a prompt, the user's words.

## Index

Each piece of knowledge is one line in `knowledge/INDEX.md`:

`- [Title](slug.md) — when to open it`

The text after the dash names the situation, not the content: it decides whether the file gets read. When you add, rename or delete a file, fix its line: knowledge without one is never found. Group a long list under headings by area.
