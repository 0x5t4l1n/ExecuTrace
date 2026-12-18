---
description: Record a terminal session with exectrace record and stop, preview it with replay --dry-run, then replay it. Includes the --path option the default prompts get wrong.
---

# Quickstart

This walkthrough records two commands and a new file, then replays them.

!!! warning "Pass `--path ~/.exectrace` when you record"
    In version 1.0.2, `exectrace record` asks where to store data and offers `~/.exectrace/workflows` as the default. `stop`, `list`, `replay`, `edit` and `delete` always look in `~/.exectrace` (or `$EXECTRACE_HOME`). If you accept the default prompt, `stop` fails with `No active recording found`. Passing `--path ~/.exectrace` and `--format json` avoids the prompts and makes the two sides agree. See [Troubleshooting](troubleshooting.md#stop-says-no-active-recording-found).

## 1. Start recording

```bash
cd ~/project
exectrace record setup --root . --format json --path ~/.exectrace
```

```text
Recording started for workflow 'setup'.
Root directory: /home/you/project
Storage format: JSON
Storage path: /home/you/.exectrace
Run your commands, then execute: exectrace stop
```

`--root` is the directory whose files are tracked. It defaults to the current directory.

## 2. Do the work

```bash
mkdir site
echo "hello" > site/a.txt
```

## 3. Flush history, then stop

Bash normally writes its history to disk when the shell exits. Write it now so `stop` can see your commands:

```bash
history -a
exectrace stop
```

```text
Recording stopped. Saved workflow 'setup' with 3 actions.
```

That is two commands and one created file. The workflow holds the commands added to the history file since you started, plus one action per file that was created, changed or deleted under the root. If it reports fewer actions than you expect, see [Troubleshooting](troubleshooting.md#stop-saved-fewer-actions-than-expected).

## 4. List and inspect

```bash
exectrace list
```

```text
Available workflows:
  - setup [json]
```

## 5. Preview the replay

```bash
exectrace replay setup --explain --dry-run
```

```text
[1] Execute command in /home/you/project: mkdir site
[1] DRY-RUN: command
[2] Execute command in /home/you/project: echo "hello" > site/a.txt
[2] DRY-RUN: command
[3] Create file: site/a.txt
[3] DRY-RUN: file_create
Replay complete. Processed 3 action(s).
```

Nothing ran. `--explain` printed what each step would do and `--dry-run` skipped the execution.

## 6. Replay for real

Run it from the same directory you recorded in. File actions are written relative to the directory you replay from.

```bash
rm -rf site
exectrace replay setup
```

```text
[1] RUN: mkdir site
[2] RUN: echo "hello" > site/a.txt
[3] WRITE: site/a.txt
Replay complete. Processed 3 action(s).
```

## Next

- [Replaying](replaying.md): `--smart` to skip completed steps and resume after a failure.
- [Workflow Files](workflows.md): what is inside the saved file.
- [Safety and Privacy](safety.md): what gets recorded and what does not get redacted.
