---
description: How exectrace replay works, what --dry-run, --explain and --smart do, how smart replay resumes after a failure, and when a replay stops.
---

# Replaying

```bash
exectrace replay NAME [--dry-run] [--explain] [--smart]
```

`replay` looks for `NAME` as JSON first, then as XML, in the storage directory. If neither exists it prints `Error: Workflow 'NAME' not found in JSON or XML format` and exits with code 2.

!!! danger "A workflow is a script"
    Commands run through the shell (`shell=True`) with your permissions, and file actions overwrite or delete paths. Read a workflow before you replay it, especially one you did not record: `exectrace replay NAME --explain --dry-run` prints every step without running anything.

## The three modes

| Flag | What it does | Writes replay state? |
| --- | --- | --- |
| none | Runs every action in order. | No |
| `--explain` | Prints a description of each action before it runs. | No |
| `--dry-run` | Prints `DRY-RUN: <type>` for each action and runs nothing. | No |
| `--smart` | Skips actions that an earlier smart replay finished, and saves progress after each successful action. | Yes |

The flags combine. `--explain --dry-run` is the safest first look. `--smart --dry-run` shows which actions remain without changing the saved progress.

## What each step prints

```text
[1] RUN: mkdir site
[2] RUN: echo "hello" > site/a.txt
[3] WRITE: site/a.txt
Replay complete. Processed 3 action(s).
```

File deletions print `DELETE: <path>`. The final count is the number of actions in the workflow, including steps that were skipped or only previewed.

## When a replay stops

A command that exits with a non-zero status stops the replay. You see the shell's own error, then:

```text
Execution error: Command failed with code 2: export API_KEY=<REDACTED> && echo done
```

`exectrace` exits with code 3. Actions before the failure have already run and are not rolled back.

## Resume with `--smart`

Smart replay identifies each action by a SHA-256 hash of its type and payload and stores the hashes of finished actions in `state/replay_state_NAME.json`. This is the sequence from a real run where step 2 fails:

```text
$ exectrace replay demo --smart
[1] RUN: echo hello > out.txt
[2] RUN: export API_KEY=<REDACTED> && echo done
Execution error: Command failed with code 2: ...

$ exectrace replay demo --smart
[1] SKIP (smart): command
[2] RUN: export API_KEY=<REDACTED> && echo done
```

Step 1 was checkpointed when it succeeded, so the second run skips it and retries step 2. Fix the failing action with [`exectrace edit`](workflows.md#edit-a-saved-workflow) and run `--smart` again.

Two actions with the same type and payload share one hash, so after one smart replay finishes both are skipped. To start over, delete `state/replay_state_NAME.json`.

## Things that surprise people

- **Redacted commands do not run as recorded.** A secret that matched the redaction filter is saved as `<REDACTED>`, and the shell reads `<` as input redirection. Edit the command before replaying. See [Safety and Privacy](safety.md).
- **File paths follow your current directory.** Commands run in the absolute `cwd` they were recorded with, but `file_create`, `file_modify` and `file_delete` paths are relative, so they resolve against the directory you run `replay` from. Run it from the directory you used as `--root`.
- **Replaying on another machine** needs the `cwd` values in the file to exist there. Edit them first.
