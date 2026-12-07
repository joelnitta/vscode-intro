---
title: 'Setting up Claude Code'
teaching: 15
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions

- How do I install the Claude Code extension and connect it to an API key?
- How do I ask the agent something, and how do I control what it is allowed to do?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Install the Claude Code extension in VS Code.
- Configure Claude Code to use the API key provided by the instructor, without putting the key in the project.
- Open the Claude Code panel and send a first, read-only prompt.
- Explain what the permission modes do and choose a safe one.

::::::::::::::::::::::::::::::::::::::::::::::::

## Install the extension

1. Click the **Extensions** icon in the Activity Bar (four squares).
2. Search for **Claude Code**.
3. Check that the publisher is **Anthropic** (the extension ID is `anthropic.claude-code`), then click **Install**.

::::::::::::::::::::::::::::::::::::: caution

### Only install extensions you trust

Extensions run on your computer with the same access as VS Code itself. Anyone can publish
one, and some copy the names of popular ones. Always check the publisher before you install.

::::::::::::::::::::::::::::::::::::::::::::::::

## Connect Claude Code to the API key

Claude Code can sign in with a personal Claude account, but in this workshop we use an
**API key** from your instructor instead. An API key is a long secret string beginning with
`sk-ant-`. Anyone who has it can spend money on the account it belongs to, so **treat it like a
password**.

We store the key in a Claude Code settings file **in your home folder**, *not* in the project
folder. That way it can never be accidentally committed to git or shared with your project.

1. In VS Code, choose **File > Open File...** and go to your home folder.
   Open the hidden folder `.claude` (create it if it doesn't exist) and create a file
   called `settings.json` in it.

   - macOS/Linux: `~/.claude/settings.json`
   - Windows: `C:\Users\<your-user-name>\.claude\settings.json`

2. Paste in the following, replacing the placeholder with the key from your instructor:

   ```json
   {
     "env": {
       "ANTHROPIC_API_KEY": "sk-ant-PASTE-YOUR-WORKSHOP-KEY-HERE"
     }
   }
   ```

3. Save the file, and then quit and restart VS Code so that Claude Code picks up the setting.

::::::::::::::::::::::::::::::::::::: callout

### Hidden folders

Folders whose names start with a dot, like `.claude`, are hidden by default.
In the macOS file dialog press <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> to show them.
In Windows File Explorer, choose **View > Show > Hidden items**.
If the folder doesn't exist yet, you can create it in the VS Code terminal with `mkdir ~/.claude`.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: instructor

These details change between extension versions. **Test the whole flow with the current extension
before the workshop.**

- The first time Claude Code sees the key, it asks whether to use it. Learners should accept.
  The choice can be changed later with `/config` (the "Use custom API key" setting).
- If the panel still shows a sign-in screen after a restart, try (a) quitting VS Code completely and
  starting it from a terminal with `code .`, or (b) putting the variable in VS Code's own setting
  `claudeCode.environmentVariables` instead (Settings > search "Claude Code environment").
- On the sign-in screen, the **"Anthropic Console"** option is a *browser* sign-in to an Anthropic
  Console account. It is **not** the way to use a shared workshop key.

::::::::::::::::::::::::::::::::::::::::::::::::

## Open the Claude Code panel

Open the Claude Code panel in one of these ways:

- click the **Spark** icon (✱) in the Activity Bar, or in the top-right corner of the editor when a file is open,
- or open the Command Palette and run **Claude Code: Open in Side Bar**.

<!-- FIXME: add a screenshot of the Claude Code panel here: fig/claude-panel.png -->

At the bottom of the panel is the **prompt box** where you type requests. Claude Code works
inside your **workspace folder** (`field-notes`).

## Your first prompt

Start with something that only *reads*. Type this and press <kbd>Enter</kbd>:

```text
What files are in this folder, and what do you think this project is about?
```

Claude will look at the files (you will see it reporting what it reads) and give you a summary.
Nothing has been changed: check the Source Control view, which should still show no changes.

::::::::::::::::::::::::::::::::::::: callout

### The open file and your selection are shared

Claude Code automatically sees **which file you have open** and **any text you have selected**.
That is handy ("explain the selected lines"), but remember it when a file contains something
you don't want to send.

::::::::::::::::::::::::::::::::::::::::::::::::

## Permission modes: how much freedom does the agent get?

Before Claude edits a file or runs a command, it may need your **permission**. The current
**mode** is shown at the bottom of the prompt box; click it to change modes. The main ones are:

| Mode | What it does | When to use |
|---|---|---|
| **Manual** | Asks you before editing files and before most commands | **Use this today.** You see every change before it happens |
| **Plan** | Only investigates and proposes a plan; makes no changes until you approve | Before larger tasks |
| **Accept edits** | Edits files in your workspace without asking | Once you are experienced and your work is committed |
| **Auto** | An automatic checker decides which actions are safe enough to allow | Experienced users |

When Claude wants to run a command, it shows you the exact command and asks you to allow it.
**Read the command before you click allow.** If you don't understand it, choose to deny it and ask
Claude what it would do.

::::::::::::::::::::::::::::::::::::: challenge

## Ask, don't change

Use read-only prompts to answer the following. Compare Claude's answers with what you found
yourself in the earlier episode.

1. How many observations are there for each site?
2. What problems can you find in `observations.csv`? Please don't change anything.

Did Claude find everything on your list? Did it find anything you missed? Did it get anything wrong?

:::::::::::::::::::::::: solution

Answers will vary, since the agent doesn't give exactly the same response every time. There are
25 data rows: North Pond 10 (one of them written `north pond`), Oak Woods 9, Meadow 6.
Claude usually finds the inconsistent dates, misspellings, duplicate row, blank count, `two`, and `-3`.
Check its counts against the file: agents sometimes miscount, especially if they "eyeball"
the file instead of running a command to count.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## What does it cost?

Type `/usage` in the prompt box. What does it show for your session so far?

:::::::::::::::::::::::: solution

When you use an API key, `/usage` shows the cost and number of tokens used in the
current session. Longer conversations and bigger files cost more, because more text is sent
with every request. Starting a fresh conversation with `/clear` when you switch tasks keeps
costs (and confusion) down.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Install Claude Code from the Extensions view; check the publisher is Anthropic.
- Store the API key in `~/.claude/settings.json`, never inside a project folder.
- Open the panel with the Spark icon and start with read-only questions.
- Claude sees the open file and your selected text.
- Use Manual mode while learning, and read every command before allowing it.

::::::::::::::::::::::::::::::::::::::::::::::::
