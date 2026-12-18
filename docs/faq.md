---
description: Answers to common ExecuTrace questions about what is recorded, Windows support, sharing workflows, replay safety and the Python API.
---

# FAQ

## Does ExecuTrace send my commands anywhere?

No. The source has no network imports and no third-party dependencies. Workflows are files under `~/.exectrace` or `$EXECTRACE_HOME`.

## Does it record commands from other terminals?

Yes. It reads new lines from your history file, so any terminal that writes to `~/.bash_history` or `~/.zsh_history` during the recording contributes commands. Close or flush other shells first if you want a clean recording.

## Why are my commands missing after `stop`?

Bash writes history when a shell exits. Run `history -a` before `exectrace stop`. See [Troubleshooting](troubleshooting.md#stop-saved-fewer-actions-than-expected).

## Does it work on Windows?

The README lists Linux and macOS. Command capture reads `~/.bash_history` or `~/.zsh_history`, which a native Windows shell does not write. Without a history file, only file changes are recorded.

## Can I replay a workflow on another machine?

Yes, after editing it. Commands carry the absolute `cwd` of the machine that recorded them, and file actions resolve against the directory you replay from. Change the `cwd` values with `exectrace edit` and replay from the matching folder.

## Is it safe to replay a workflow someone sent me?

Treat it like a shell script from that person. Commands run through the shell with your permissions and file actions overwrite or delete paths. Run `exectrace replay NAME --explain --dry-run` and read the output first. See [Safety and Privacy](safety.md).

## What is the difference between `--dry-run` and `--smart`?

`--dry-run` prints each step and runs none of them. `--smart` runs steps for real but skips the ones an earlier smart replay finished. `--smart --dry-run` shows what would remain without changing the saved progress.

## Does replay undo anything or roll back on failure?

No. Replay stops at the first command that exits non-zero. Earlier steps stay applied. Use `--smart` to resume from the failed step.

## Can I edit a recorded workflow?

Yes. `exectrace edit NAME` adds, removes and views actions. To change one action, remove it and add a corrected one. You can also edit the JSON file in a text editor.

## Are my API keys and passwords removed from recordings?

Only some. The filter redacts `key=value` style secrets and `Authorization: Bearer` headers in commands. It does not redact `--password value`, `curl -u user:pass`, URL credentials or file contents. See [Safety and Privacy](safety.md#what-it-does-not-catch).

## Why is the package called `exectrace-workflow` but the command `exectrace`?

The PyPI project name is `exectrace-workflow`. The installed command and the Python package are both `exectrace`.

## Can I use it from Python?

Yes. `from exectrace import Workflow, Action` gives you the models, and the storage classes load, save and list workflows. See [Storage](storage.md#python-api).
