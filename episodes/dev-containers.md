---
title: 'Bonus: dev containers'
teaching: 25
exercises: 20
---

:::::::::::::::::::::::::::::::::::::: questions

- How can I give everyone on a project the same tools, without installing them on each computer?
- How can I limit what an AI agent can reach on my computer?
- What are a dev container, a container image, and a `Dockerfile`?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain what a dev container is and why it is useful when working with an AI agent.
- Write a `Dockerfile` that installs the software a project needs.
- Write a `devcontainer.json` that builds the container and installs Claude Code inside it.
- Reopen a project in a dev container, and rebuild it after changing the `Dockerfile`.
- Describe what a dev container does and does not protect.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

### This episode is optional

This episode is not part of the half-day workshop. You can do it at the end if there is time, or
on your own afterwards. It needs **Docker**, which is not in the main setup: see
[Install Docker](#install-docker) below.

This episode only shows what you need to use containers from VS Code. For a full introduction, see
the Carpentries lesson
[Reproducible Computational Environments Using Containers](https://carpentries-incubator.github.io/docker-introduction/).

::::::::::::::::::::::::::::::::::::::::::::::::

## Why use a container?

So far, Claude Code has worked directly on your computer. That raises two problems.

1. **"It works on my computer."** Your project may need extra programs, and the right
   versions of them. Each collaborator has to install them, and each computer ends up a little
   different. The agent has the same problem: it can only use the programs installed where it runs.
2. **The agent can reach more than your project.** When the agent runs a command, it runs with
   your user account, so a mistaken command could in principle read or change files anywhere in your
   home folder.

A **container** helps with both. A container is like a lightweight, separate computer running
inside your own. It has its own operating system (usually Linux) and its own programs, and it can
only see the folders you choose to share with it.

Three words to know:

- A **`Dockerfile`** is a text file with the recipe for building a container: which operating
  system to start from and which programs to install.
- An **image** is what you get when you build a `Dockerfile`: a ready-made, saved environment.
- A **container** is a running copy of an image. You can throw it away and start a fresh one at any time.

A **dev container** ("development container") is a container that VS Code opens your project in.
The VS Code window looks the same as before, but the terminal, the extensions, and Claude Code all run
*inside* the container. The instructions for building it live in your project, in a folder called
`.devcontainer`, so they are tracked by git and shared with everyone who works on the project.

## Install Docker

To build and run containers you need a container engine. The one VS Code supports officially is
**Docker**.

- **Windows and macOS:** install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
  On Windows, Docker Desktop uses WSL 2. Accept this when the installer offers it.
- **Linux:** install [Docker Engine](https://docs.docker.com/engine/install/) for your distribution.

Start Docker before you continue. Then check that it works by running this in a terminal:

```bash
docker run --rm hello-world
```

You should see a message beginning `Hello from Docker!`.

::::::::::::::::::::::::::::::::::::: callout

### Docker Desktop licences

Docker Desktop is free for personal use, education, non-commercial open-source projects, and small
businesses. Larger organisations need a paid subscription. If that applies to you, ask your IT
department which container tool to use. Alternatives such as Podman can work with dev containers,
but VS Code does not officially support them.

::::::::::::::::::::::::::::::::::::::::::::::::

Next, install the **Dev Containers** extension in VS Code. In the Extensions view, search for
**Dev Containers** and check that the publisher is **Microsoft** (the extension ID is
`ms-vscode-remote.remote-containers`).

## Start from a clean state

As always before a change, make sure that the Source Control view shows no uncommitted changes
in your `field-notes` project.

## Write a Dockerfile

Our project is a CSV file and some Markdown notes. A useful tool for that is
[csvkit](https://csvkit.readthedocs.io/), a set of commands for working with CSV files, such as
`csvstat` (summary statistics for each column) and `csvlook` (show a CSV file as a table).
Instead of installing it on your own computer, we will install it in the container.

1. In the Explorer, create a new folder called `.devcontainer` (with the leading dot) in
   `field-notes`.
2. Inside it, create a file called `Dockerfile` (no file extension) with this content:

```dockerfile
# Start from a ready-made Ubuntu Linux image for dev containers, from Microsoft
FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# Install the extra programs this project needs
RUN apt-get update \
    && apt-get install -y --no-install-recommends csvkit \
    && rm -rf /var/lib/apt/lists/*

# Make a folder for Claude Code's settings, owned by the "vscode" user
RUN mkdir -p /home/vscode/.claude && chown vscode:vscode /home/vscode/.claude
```

Line by line:

- `FROM` names the image to start from. Microsoft's `devcontainers/base` images come with git
  and a user account called `vscode`, which makes them a good starting point. The part after the
  colon (`ubuntu-24.04`) is a **tag** that picks the version, so that the container doesn't
  change under you when a newer Ubuntu comes out.
- `RUN` runs a command while the image is being built. `apt-get` is Ubuntu's package manager.
  We update its list of packages, install `csvkit`, and then delete the downloaded list so the image
  stays small. The `\` at the end of a line continues the command on the next line.
- The last `RUN` makes a folder for Claude Code's settings. We use it in the next section.

## Write devcontainer.json

The second file tells VS Code how to use the `Dockerfile`. In `.devcontainer`, create
`devcontainer.json`:

```json
{
  "name": "field-notes",
  "build": {
    "dockerfile": "Dockerfile"
  },
  "remoteUser": "vscode",
  "customizations": {
    "vscode": {
      "extensions": ["anthropic.claude-code"],
      "settings": {
        "claudeCode.initialPermissionMode": "manual"
      }
    }
  },
  "mounts": [
    "source=claude-code-config,target=/home/vscode/.claude,type=volume"
  ],
  "containerEnv": {
    "CLAUDE_CONFIG_DIR": "/home/vscode/.claude"
  }
}
```

- `name` is the name VS Code shows for the container.
- `build` says to build the image from our `Dockerfile`, in the same folder.
- `remoteUser` means you (and Claude) work as the ordinary user `vscode`, not as the all-powerful
  `root` user.
- `customizations` lists the VS Code extensions to install **inside** the container. Most
  extensions that you installed on your computer don't run in the container automatically, so we
  list Claude Code here. It also sets VS Code settings for the container: here, that Claude Code
  always starts in **Manual** mode, for everyone who opens the project.
- `mounts` and `containerEnv` give Claude Code a place to keep its settings (including the API
  key) that is **outside** the project folder and survives when the container is rebuilt. It is a
  Docker **volume**: storage managed by Docker, separate from your files.

::::::::::::::::::::::::::::::::::::: caution

### No secrets in `.devcontainer`

The `.devcontainer` folder is part of your project and will be committed and shared, so never put
an API key or password in `Dockerfile` or `devcontainer.json`. We put the key in the volume
instead, as described below.

::::::::::::::::::::::::::::::::::::::::::::::::

Commit both files with a message such as `Add dev container with csvkit`.

## Reopen the project in the container

Open the Command Palette and run **Dev Containers: Reopen in Container**. VS Code may also
offer this in a notification, since it has noticed the `.devcontainer` folder.

![VS Code notices the dev container configuration and offers to reopen the folder in a container.](fig/devcontainer-reopen.png){alt='Screenshot of VS Code with the field-notes folder open, including a .devcontainer folder. A notification at the bottom right says "Folder contains a Dev Container configuration file. Reopen folder to develop in a container", with the button Reopen in Container outlined in orange, and Don’t Show Again.'}

The first time, this takes a few minutes: Docker downloads the base image, runs the steps in your
`Dockerfile`, and VS Code installs its server and the Claude Code extension in the container.
Click **show log** in the notification if you want to watch. Next time it starts much faster, because
the image is saved.

When it is ready, the indicator at the bottom-left corner of the window shows
**Dev Container: field-notes** (followed by the name of your Docker setup). The Explorer shows the same files as before: the project folder
on your computer is **shared** with the container, not copied, so changes made in the container
appear in your real files and in git.

Open a terminal (**View > Terminal**) and try:

```bash
whoami
csvlook observations.csv | head
```

`whoami` prints `vscode`, the user inside the container. `csvlook` works, even though you never
installed csvkit on your own computer.

![Working inside the container. The indicator (orange) shows where VS Code is connected, the terminal (blue) runs commands in the container, and Claude Code starts in Manual mode (green).](fig/devcontainer-terminal.png){alt='Screenshot of VS Code connected to a dev container. The indicator at the bottom left, outlined in orange, reads "Dev Container: field-notes @ desktop-linux". In the terminal, outlined in blue, the command whoami prints vscode, and csvlook observations.csv shows the first rows of the data as a table. In the Claude Code panel on the right, the mode button reads Manual, outlined in green.'}

## Connect Claude Code inside the container

Claude Code inside the container can't see `~/.claude/settings.json` on your computer, so it
needs the API key once more. In the container's terminal, run:

```bash
code ~/.claude/settings.json
```

This opens a new, empty file in the container's settings volume. Paste in the same content as in
[Setting up Claude Code](claude-code-setup.md#connect-claude-code-to-the-api-key), with your
workshop key, and save. Then run **Developer: Reload Window** from the Command Palette.

![Opening Claude Code's settings file inside the container from the terminal (orange), and the line that gives it the API key (blue).](fig/devcontainer-settings.png){alt='Screenshot of VS Code. In the terminal, outlined in orange, the command code ~/.claude/settings.json has been run. The editor above shows settings.json with the line "apiKeyHelper": "echo sk-ant-PASTE-YOUR-WORKSHOP-KEY-HERE", outlined in blue.'}

Open the Claude Code panel. As before, Claude Code asks you to trust the folder. This time it
starts in **Manual** mode straight away, because of the setting in `devcontainer.json`.

Because the settings are in a volume, you only need to do this once: they are kept when the
container is rebuilt. They are also kept *out* of your project folder, so they can't be committed.

::::::::::::::::::::::::::::::::::::: challenge

## Let the agent use the new tools

Ask Claude:

```text
Use csvstat to summarise observations.csv. Which column has missing values?
Don't change any files.
```

Watch the command Claude asks to run, and read it before you allow it. Did Claude use
`csvstat`? Does its answer agree with what you know about the data?

:::::::::::::::::::::::: solution

Claude should ask to run something like `csvstat observations.csv`. csvstat reports, for each
column, the data type, whether it has missing values, and the most common values. The `count`
column has one missing value (the Canada Goose row that was "too far to count"), unless you have
already changed it in an earlier episode. csvstat also reports `count` as **text**, not numbers,
because one count is written as `two`. Because `csvstat` is a real program doing the counting,
its numbers are more trustworthy than an agent's guess from reading the file.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Add a tool and rebuild

When the project needs another program, add it to the `Dockerfile` and **rebuild** the
container. Everyone else on the project gets the same program the next time they rebuild.

::::::::::::::::::::::::::::::::::::: challenge

## Add pandoc

[Pandoc](https://pandoc.org/) converts documents between formats, for example from Markdown to HTML.

1. Edit the `Dockerfile` so that it installs `pandoc` as well as `csvkit`.
2. Run **Dev Containers: Rebuild Container** from the Command Palette.
3. In the terminal, check that `pandoc --version` works.
4. Ask Claude to convert `notes.md` into `notes.html` with pandoc. Review the command, then open the
   result in the editor.
5. Commit the change to the `Dockerfile` with a helpful message. Should `notes.html` be
   committed too?

:::::::::::::::::::::::: solution

Add `pandoc` to the same `apt-get install` line:

```dockerfile
    && apt-get install -y --no-install-recommends csvkit pandoc \
```

After the rebuild, `pandoc --version` prints the version number. Claude should propose a command
like `pandoc notes.md -o notes.html`.

Whether to commit `notes.html` is a judgement call: it can be regenerated from `notes.md` at any
time, so many projects leave such generated files out of git. Either way, commit the `Dockerfile`
change separately, so the history shows when and why pandoc was added.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## What a container does and doesn't protect

A dev container is a useful **extra** layer of safety when working with an agent, but it is not a
complete one.

| Inside the container, the agent… | |
|---|---|
| **cannot** see your home folder, your other projects, or your files outside `field-notes` | ✅ |
| **cannot** use programs on your computer that aren't installed in the container | ✅ |
| **can** still change or delete files in your project folder, because the folder is shared | ⚠️ git is still your undo button |
| **can** still use the internet | ⚠️ |
| **can** read anything else inside the container, including the API key in its settings | ⚠️ |

So keep following the working cycle (commit, prompt, review, verify, commit), and keep secrets
and restricted data out of the project and out of the container.

::::::::::::::::::::::::::::::::::::: callout

### Going further

- Anthropic publishes a
  [reference dev container for Claude Code](https://code.claude.com/docs/en/devcontainer)
  that adds a **firewall** limiting which websites the container can reach. It is meant for
  experienced users who want to let the agent work with fewer permission prompts.
- Dev containers also work in the cloud: GitHub Codespaces can build a container from the same
  `.devcontainer` folder.
- To learn more about images, `Dockerfile`s, and using containers in research, work through
  [Reproducible Computational Environments Using Containers](https://carpentries-incubator.github.io/docker-introduction/),
  especially the episode
  [Creating Your Own Container Images](https://carpentries-incubator.github.io/docker-introduction/creating-container-images.html).

::::::::::::::::::::::::::::::::::::::::::::::::

## Leaving the container

To go back to working on your computer, click the indicator at the bottom-left corner and choose
**Reopen Folder Locally**. Your files are unchanged, because they were your real files all along.
The container's programs (csvkit, pandoc) are no longer available until you reopen it.

::::::::::::::::::::::::::::::::::::: keypoints

- A dev container runs your project's tools, and the agent, in an isolated Linux environment defined by files in `.devcontainer`.
- A `Dockerfile` is the recipe for the environment; rebuild the container after you change it.
- `devcontainer.json` tells VS Code how to build the container and which extensions to install in it.
- Commit `.devcontainer` so that collaborators get the same environment, but never put secrets in it.
- A container limits what the agent can reach, but it can still change your project files, so keep using git.

::::::::::::::::::::::::::::::::::::::::::::::::
