---
description: Fixes for common ExecuTrace problems, including "No active recording found", empty recordings, failed replays and files written to the wrong place.
---

# Troubleshooting

## stop says "No active recording found"

```text
Error: No active recording found. Start one with 'exectrace record <name>'.
```

`record` saved its state under the path you gave it, and `stop` looked in `~/.exectrace` (or `$EXECTRACE_HOME`). They differ when you accept the default prompt, which is `~/.exectrace/workflows`.

Find the stranded recording:

```bash
find ~/.exectrace -name active_recording.json
```

Then start again with the base directory spelled out:

```bash
exectrace record NAME --format json --path ~/.exectrace
```

See [Storage](storage.md#path-and-exectrace-home).

## list shows nothing after a recording

Same cause. A workflow saved with a custom `--path` is in `PATH/workflows/`, and `list` only reads `~/.exectrace/workflows/` or `$EXECTRACE_HOME/workflows/`. Set `EXECTRACE_HOME` to that base directory, or record with `--path ~/.exectrace`.

## stop saved fewer actions than expected

- **No commands recorded.** Bash writes history when the shell exits. Run `history -a` before `exectrace stop`. If neither `~/.bash_history` nor `~/.zsh_history` exists, only file changes are recorded.
- **Commands from before `record` are not included.** Only history lines added after the recording started are captured.
- **A file change is missing.** Files are compared by hash, so rewriting a file with the same content is not a change. Files inside a `.git` folder and files outside `--root` are never tracked.

## I used --format xml and got JSON

In 1.0.2 `stop` always saves JSON. XML files can be created through the Python API. See [Storage](storage.md#formats).

## A replay stopped with "Command failed with code N"

A recorded command exited non-zero, so replay stopped and exited with code 3. Earlier steps already ran. Fix the action with `exectrace edit NAME`, then run `exectrace replay NAME --smart` to skip the steps that worked. See [Replaying](replaying.md#resume-with-smart).

## A replayed command fails with a shell syntax error

If the command contains `<REDACTED>`, the secret filter changed it when it was recorded and the shell reads `<` as redirection. Open the workflow with `exectrace edit NAME`, remove that action and add a corrected one.

## Files were written in the wrong place

`file_create` and `file_modify` paths are relative to the directory you run `exectrace replay` from, not to the recorded root. Change into the directory you used as `--root` and replay again.

## Workflow 'NAME' not found in JSON or XML format

```text
Error: Workflow 'NAME' not found in JSON or XML format
```

Check the name with `exectrace list`, and check that `EXECTRACE_HOME` is the same in this shell as when you saved it.

## Recording is slow or the workflow file is huge

Every file under `--root` is read and hashed twice, and every changed file is stored in full. Point `--root` at the project folder instead of your home directory.

## Still stuck

Open an issue on [GitHub](https://github.com/0x5t4l1n/ExecuTrace/issues) with your ExecuTrace and Python versions, your operating system, the exact command, and the full error output. Remove any secrets first.
