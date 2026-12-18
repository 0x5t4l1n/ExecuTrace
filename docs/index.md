---
title: Record and replay terminal workflows
description: ExecuTrace is a Python CLI that records the terminal commands and file changes of a session as a workflow file, then replays it with dry-run, explain and smart modes.
---

# ExecuTrace

**Record what you did in a terminal session, save it as a workflow file, and replay it later.**

ExecuTrace is a Python command line tool and library. When you start a recording it notes where your shell history ends and takes a SHA-256 snapshot of every file under a root directory. When you stop, it saves the commands you ran since then and the files that were created, changed or deleted as one workflow file. `exectrace replay` runs that workflow again.

!!! warning "Replay runs the commands stored in the file"
    Each recorded command is run through the system shell, and recorded files are written back to disk. Only replay workflows you recorded yourself or have read. See [Safety and Privacy](safety.md).

## Where to start

| If you want to... | Read |
| --- | --- |
| Install the package | [Installation](installation.md) |
| Record and replay your first workflow | [Quickstart](quickstart.md) |
| Know what a workflow file contains | [Workflow Files](workflows.md) |
| Preview a replay, or resume one that failed | [Replaying](replaying.md) |
| See every command and flag | [CLI Reference](cli.md) |
| Understand what is captured and what is not redacted | [Safety and Privacy](safety.md) |
| Fix a specific error message | [Troubleshooting](troubleshooting.md) |

## What it does

- Reads new lines from `~/.bash_history` or `~/.zsh_history` since the recording started.
- Compares file snapshots to find created, modified and deleted files, and stores the content of created and modified files in the workflow.
- Saves the workflow as JSON, with an XML backend available through the Python API.
- Replays with `--dry-run` (print only), `--explain` (describe each step) and `--smart` (skip steps already completed).
- Edits a saved workflow from an interactive menu with `exectrace edit`.

## What it does not do

- It does not watch a terminal live. It reads the shell history file, so commands appear only after your shell has written them.
- It does not undo anything. Replaying a workflow applies its steps again.
- It makes no network connections and has no third-party dependencies.

## Requirements

Python 3.9 or newer. Command capture needs a bash or zsh history file in your home directory.
