---
description: Complete reference for the exectrace command line: record, stop, replay, list, edit and delete, with every flag and exit code.
---

# CLI Reference

```text
exectrace {record,stop,replay,list,edit,delete} ...
```

Running `exectrace` with no command prints the help text and exits with code 1.

## record

Start recording a workflow.

```bash
exectrace record NAME [--root DIR] [--format {json,xml}] [--path DIR]
```

| Argument | Default | Meaning |
| --- | --- | --- |
| `NAME` | required | Workflow name. It becomes the file name. |
| `--root DIR` | `.` | Directory whose files are tracked for changes. |
| `--format` | prompts | `json` or `xml`. In 1.0.2, `stop` saves JSON either way. |
| `--path DIR` | prompts | Base storage directory. Use `~/.exectrace`. See [Storage](storage.md#path-and-exectrace-home). |

If `--path` or `--format` is missing, `record` asks for it interactively.

## stop

Stop the current recording and save the workflow.

```bash
exectrace stop
```

Prints `Recording stopped. Saved workflow 'NAME' with N actions.` If no recording is active it prints `Error: No active recording found...` and exits with code 2.

## replay

```bash
exectrace replay NAME [--dry-run] [--explain] [--smart]
```

| Flag | Meaning |
| --- | --- |
| `--dry-run` | Print each step without executing it. |
| `--explain` | Describe each step before running it. |
| `--smart` | Skip steps an earlier smart replay finished. |

Details are in [Replaying](replaying.md).

## list

```bash
exectrace list [--json]
```

Lists workflows from both formats, with the formats shown in brackets. `--json` prints a JSON array of names. With nothing saved it prints `No workflows found.` and exits with code 0.

## edit

```bash
exectrace edit NAME
```

Opens an interactive menu to add, remove or view actions. See [Workflow Files](workflows.md#edit-a-saved-workflow).

## delete

```bash
exectrace delete NAME [--force]
```

Deletes the JSON and XML files for `NAME`. Without `--force` it asks `Delete workflow 'NAME' (json)? (y/n)`. It prints `Workflow 'NAME' not found in any format.` and exits with code 1 if there is nothing to delete. It does not delete the replay state file.

## Environment

| Variable | Effect |
| --- | --- |
| `EXECTRACE_HOME` | Base storage directory for every command except where `record --path` overrides it. Default `~/.exectrace`. |

## Exit codes

| Code | When |
| --- | --- |
| 0 | The command succeeded, or you declined a delete. |
| 1 | No command was given, or `delete` found nothing. |
| 2 | A workflow or active recording was not found, or a file could not be deleted. |
| 3 | A replayed command exited with a non-zero status. |
| 99 | Any other unexpected error. |
| 130 | You pressed Ctrl+C. |
