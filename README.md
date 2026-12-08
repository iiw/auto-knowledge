# auto-knowledge

A short text for your `CLAUDE.md` that teaches Claude to keep notes about your project.

After each task Claude looks back at what happened, picks out what is worth remembering and writes it down in a `knowledge` folder inside your project. The next time, it starts with those notes at hand instead of from scratch.

## What you get

- **You explain things once.** What you told Claude about your project and your preferences is written down, so you don't have to repeat it.
- **Solved problems stay solved.** Claude notes what went wrong, what fixed it and what didn't work.
- **The notes are yours.** They are ordinary text files in your project. You can read, edit or delete any of them.
- **Nothing to install.** It is one short text. You can read it in a few minutes and change any rule you don't like.

## How to use it

1. Copy everything from [CLAUDE.md](CLAUDE.md) and paste it at the end of the `CLAUDE.md` in your project. If your project has none, copy the whole file.
2. Decide what Claude may write down (see the next section).
3. Work as usual. Claude creates the `knowledge` folder itself and tells you in one line what it noted after a task.

Look through the notes from time to time: fix what is wrong and delete what is useless. Claude writes them in the language your project uses, or in yours if there is none.

## Decide what goes into the notes

Good notes are specific. Claude may write down your own words, names of people, companies and projects, addresses of internal systems, file locations and pieces of real data.

The text asks Claude not to record secrets or personal data. But it doesn't say what counts as personal, and Claude's guess may differ from yours. Decide this yourself before you start:

- **Keep the details** if only you and people you trust will ever see the notes.
- **Leave them out** if the notes may become public. Add a line to the pasted text that says exactly what to leave out. For example: "Don't quote my messages. Don't mention names of people, companies or other projects."
- **Keep the notes to yourself.** Don't publish the `knowledge` folder at all. If you use git, add `knowledge/` to `.gitignore`.

Whatever you choose, read the notes before you share them with anyone. A written rule is a request, not a guarantee.

## Prompt injection is your responsibility

Prompt injection means instructions for the AI hidden inside ordinary text. Claude rereads its notes in later sessions and acts on them. So if a hidden instruction gets into a note, from a web page or a file Claude read, or from someone else's change, it keeps coming back.

This text does not solve that problem. You have to control what gets into the `knowledge` folder yourself. For example:

- review changes in `knowledge/` by hand, as you would review code;
- use a separate agent that checks what gets into the folder, on your machine or in CI/CD.

## What it can't do

- **It doesn't always work.** These are instructions, and Claude can skip them without telling you.
- **It doesn't know what matters to you.** Sometimes it saves something useless, and sometimes it misses the important thing.
- **It doesn't keep notes up to date.** A note can be wrong or become outdated. Claude corrects it only if it happens to notice.
- **It doesn't protect your secrets or stop prompt injection.** See the two sections above.
- **It doesn't remember across projects.** Each project collects its own notes, starting from the day you add the text. Earlier conversations are not included.
- **It doesn't make Claude smarter.** Claude only gets to reread what was written down.
- **It is made for Claude Code.** Other AI assistants may not load the notes on their own.
- **It is untested with many notes.** How it copes with hundreds of them is unknown.
