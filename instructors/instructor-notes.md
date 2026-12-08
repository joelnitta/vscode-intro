---
title: 'Instructor Notes'
---

## Overview

This half-day lesson (about 110 minutes of teaching plus 90 minutes of exercises) teaches novices to
use the Claude Code extension in VS Code safely. The central habit is the working cycle
**commit → prompt → review → verify → commit**, and git (through VS Code's Source Control view)
is presented as the essential tool for tracking who did what and undoing agent changes.

## Preparing the API key

Learners use a shared API key that you provide.

- Create a dedicated **workspace** in the [Anthropic Console](https://console.anthropic.com/) for the
  workshop, and create an API key in it.
- Set a **spending limit** on that workspace. As a rough guide, each learner's exercises use a
  modest number of requests, but costs depend on the model and how much learners experiment.
  Check usage after a pilot run.
- Hand out the key in a way that isn't public (for example, in the workshop's private chat), never in
  the lesson website, the collaborative notes document, or a public repository.
- **Revoke the key after the workshop.** Remind learners to remove it from `~/.claude/settings.json`.

## Before the workshop: checklist

- [ ] Test the whole of episode 4 with the **current** Claude Code extension on a clean machine or
      user account, especially the API key setup (the docs and UI change often).
- [ ] Check the names and locations of: the permission modes, the rewind button, `/usage`, and `/init` in the panel.
- [ ] Check that `git revert HEAD --no-edit` works in the VS Code terminal on each operating system
      (VS Code 1.149 has no built-in Revert Commit button, so episode 7 uses the terminal).
- [ ] Run through the episode 5 tasks once so you know roughly what results to expect.
- [ ] Make sure the spending limit is set and you can watch usage in the Console during the workshop.

## Screenshots

All screenshots are in `episodes/fig/`. They were taken on macOS with VS Code 1.149 and the
Claude Code extension 2.1.337, using a fresh VS Code profile (`code --user-data-dir <empty folder>`)
so that no personal extensions, settings or names appear. Git commits in the screenshots use a
dummy identity ("Aiko Learner"). The interface of both VS Code and the extension changes often:
before teaching, skim the figures and tell learners where their screen may look different.

Things that changed in recent versions and affect this lesson:

- Claude Code now starts in **Auto** permission mode. Episode 4 has learners switch to **Manual**.
- Claude Code asks you to **trust the folder** before starting. The default button is **Don't trust**.
- VS Code has no built-in **Revert Commit** command, so episode 7 uses `git revert HEAD --no-edit`
  in the terminal.
- In narrow windows, VS Code shows diffs **inline** rather than side by side.
- The Claude Code panel ignores an API key given as `"env": {"ANTHROPIC_API_KEY": ...}`, unless it
  has already been approved, and it never asks for approval. Episode 4 uses `apiKeyHelper` instead.

## Teaching tips

- **Results vary.** The agent will not give the same answer twice. Treat differences between learners
  as discussion material. They show why verification matters.
- **Narrate your reviewing.** When live coding, spend as long talking through the diff as writing the prompt.
- **Keep learners in Manual mode.** It's slower, but it means they see every change and command.
- **The sample data has deliberate problems** (inconsistent dates, misspellings, a duplicate row, a
  blank count, a count written as a word, a negative count). Some (the `-3`) can't be resolved
  from the files and should be left to a human decision. Use this to discuss when *not* to let the agent decide.
- **Git identity** errors are the most common blocker in episode 3. Have learners run the
  `git config` commands early.
- On Windows, the VS Code terminal may open PowerShell instead of Git Bash. The lesson only uses
  `ls` and `git` commands, which work in both.

## Regenerating the sample data zip

The files learners download are in `episodes/data/field-notes/`. After editing them, rebuild the zip
from the `episodes/data` folder:

```bash
rm field-notes.zip && zip -r field-notes.zip field-notes -x '.*'
```
