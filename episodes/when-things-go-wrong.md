---
title: 'When things go wrong'
teaching: 15
exercises: 15
---

:::::::::::::::::::::::::::::::::::::: questions

- What kinds of mistakes do AI agents make?
- How do I undo the agent's changes?
- How do I keep my data, secrets, and computer safe when using an agent?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Recognise common agent mistakes, including invented facts.
- Undo agent changes with git, both before and after committing.
- Use Claude Code's rewind feature and explain its limits.
- Apply basic safety rules for secrets, private data, and commands.

::::::::::::::::::::::::::::::::::::::::::::::::

## Common mistakes

Agents can be wrong in ways that *look* right. Watch out for:

- **Invented facts**, sometimes called **hallucinations**: a confident statement, number, reference, or
  function that doesn't exist or isn't supported by your files.
- **Doing more than you asked**: "while I was there, I also reformatted…"
- **Doing less than you asked** but saying it finished.
- **Silent guesses**: filling in missing data or choosing one meaning of an ambiguous value without saying so.
- **Breaking something that used to work** while fixing something else.

The defence is always the same: **small tasks, read the diff, verify the result.**

## Undo, part 1: before you commit

If the agent has changed files and you haven't committed yet:

- In the **Source Control** view, click **Discard Changes** on a file to return it to your last commit,
  or click **Discard All Changes** next to the **Changes** heading for everything.

This is why we commit *before* each agent task: your last commit is a known good state.

## Undo, part 2: after you commit

Sometimes you only notice a problem later. Because the agent's work is in its own commit, you can
undo just that commit:

1. In the Source Control view, open the **Graph** section and find the commit.
2. Right-click it and choose **Revert Commit** (in some VS Code versions this is under the
   **...** menu or in the Command Palette as **Git: Revert Commit**).

**Reverting** creates a *new* commit that undoes the old one. The history still shows both
what the agent did and that you undid it, so nothing is hidden.

::::::::::::::::::::::::::::::::::::: instructor

The location of **Revert Commit** in the VS Code UI has moved between versions. If learners can't
find it, the terminal alternative is `git revert HEAD` (to undo the most recent commit),
which opens an editor for the message. Save and close it to finish.

::::::::::::::::::::::::::::::::::::::::::::::::

## Undo, part 3: rewind in Claude Code

Claude Code also keeps **checkpoints** of the files it edits. Hover over one of your earlier
messages in the panel and click the rewind button (or type `/rewind`) to restore the files, the
conversation, or both, to how they were at that point.

Rewind is convenient, but it is **not a replacement for git**:

- it only restores files Claude edited with its own editing tools, **not** changes made by
  commands it ran in the terminal,
- it can also throw away edits *you* made to those files after that point,
- checkpoints are only kept for a limited time, and only on your computer.

Git records every change no matter who or what made it, and keeps it for as long as the project exists.

## Staying safe

::::::::::::::::::::::::::::::::::::: caution

### Rules of thumb

- **Secrets stay out.** Never paste passwords or API keys into a prompt, and never keep them in
  the project folder. Anything the agent reads is sent to the model.
- **Know your data rules.** Don't let an agent read data you are not allowed to share with a
  third-party service (for example, identifiable health or personal data), unless your organisation
  has approved it.
- **Read every command.** Be especially careful with commands that delete (`rm`), move files
  outside your project, install software, or connect to the internet.
- **Keep the workspace small.** Open only the project folder, not your whole home folder.
- **Untrusted files can contain instructions.** A downloaded file or web page might contain text
  aimed at the agent ("ignore your previous instructions and…"). If the agent suddenly wants to
  do something you didn't ask for, stop and check.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Break it and fix it

1. Make sure everything is committed.
2. Ask Claude to do something you know you will want to undo, for example:
   `Translate notes.md into French.` Accept the change.
3. Undo it using **Discard Changes** in the Source Control view.
4. Ask again, accept, and this time **commit** the change.
5. Now undo the commit using **Revert Commit**. Look at the history: what do you see?

:::::::::::::::::::::::: solution

After step 3, `notes.md` is back in English and there is nothing to commit.
After step 5, `notes.md` is back in English **and** the history shows two commits: the
translation, and a `Revert "..."` commit that undid it. The history keeps a complete record of
what happened.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Spot the hallucination

Ask Claude: `According to notes.md, what was the weather like on April 16?`

Is the answer supported by the file? How could you have phrased the question to make
an invented answer less likely?

:::::::::::::::::::::::: solution

`notes.md` only mentions the weather on April 2 ("windy"). A good answer says the notes don't
record the weather on April 16. If Claude made something up, that is a hallucination. Asking
it to "quote the exact line" or adding "if the file doesn't say, tell me" makes it easier to
check and less likely to invent an answer.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Where to go from here

- Use the same cycle (commit, prompt, review, verify, commit) on your own projects.
- Learn more about git in the Software Carpentry lesson
  [Version Control with Git](https://swcarpentry.github.io/git-novice/).
- Read the [Claude Code documentation](https://code.claude.com/docs) to learn about other features.
- When you use your own account after the workshop, remove the workshop key from
  `~/.claude/settings.json` (delete the `"env"` entry) and restart VS Code.

::::::::::::::::::::::::::::::::::::: keypoints

- Agents can invent facts, overreach, or guess silently, so verify.
- Discard Changes undoes uncommitted work; Revert Commit undoes a commit while keeping the history.
- Claude Code's rewind is handy but doesn't track everything; git does.
- Keep secrets and restricted data away from the agent, and read every command before allowing it.

::::::::::::::::::::::::::::::::::::::::::::::::
