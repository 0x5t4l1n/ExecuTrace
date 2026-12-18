---
description: The ExecuTrace workflow file format, the four action types, how recording orders actions, and how to edit a saved workflow.
---

# Workflow Files

A workflow is one file with a name, a version, two timestamps and an ordered list of actions.

## JSON example

This is a real file produced by recording two commands and one new file:

```json
{
  "name": "demo",
  "version": "1.0",
  "created_at": "2026-12-18T19:10:15.688004Z",
  "updated_at": "2026-12-18T19:10:16.065536Z",
  "actions": [
    {
      "action_type": "command",
      "timestamp": "2026-12-18T19:10:16.064522Z",
      "payload": {
        "command": "echo hello > out.txt",
        "cwd": "/home/you/project"
      }
    },
    {
      "action_type": "file_create",
      "timestamp": "2026-12-18T19:10:16.065521Z",
      "payload": {
        "path": "out.txt",
        "content_b64": "aGVsbG8K",
        "is_binary": false
      }
    }
  ]
}
```

## Action types

| `action_type` | Payload keys | On replay |
| --- | --- | --- |
| `command` | `command`, `cwd` | Runs `command` through the system shell in `cwd`. Empty commands are skipped. |
| `file_create` | `path`, `content_b64`, `is_binary` | Creates parent folders, then writes the decoded bytes to `path`. |
| `file_modify` | `path`, `content_b64`, `is_binary` | Same as `file_create`: overwrites `path` with the stored bytes. |
| `file_delete` | `path` | Removes the file, or the whole directory tree if `path` is a directory. |

`path` is stored relative to the recording root. `cwd` is stored as an absolute path.

## How recording orders actions

`exectrace stop` builds the list in this order, and replay runs it in the same order:

1. Commands, in the order they appear in the history file.
2. `file_create` actions, sorted by path.
3. `file_modify` actions, sorted by path.
4. `file_delete` actions, sorted by path.

Files are compared by SHA-256 hash, so a file that was rewritten with identical content is not recorded. Anything inside a folder named `.git` is ignored. Every other file under the root is read in full, twice, so recording in a very large directory is slow and the workflow stores the whole content of every file that changed.

## XML format

The XML backend stores the same data as attributes and `<payload key="...">` elements:

```xml
<?xml version='1.0' encoding='utf-8'?>
<workflow name="x" version="1.0" created_at="2026-12-18T19:11:44.248796Z" updated_at="2026-12-18T19:11:44.248834Z">
  <actions>
    <action type="command" timestamp="2026-12-18T19:11:44.248829Z">
      <payload key="command">echo from-xml</payload>
      <payload key="cwd">.</payload>
    </action>
  </actions>
</workflow>
```

`list`, `replay`, `edit` and `delete` read XML files. In version 1.0.2, `record` and `stop` always save JSON, even with `--format xml`. See [Storage](storage.md#formats).

## Edit a saved workflow

```bash
exectrace edit setup
```

The command prints the workflow name, format, creation time and a numbered list of actions, then shows a menu:

```text
Edit options:
  1) Add action
  2) Remove action
  3) View action details
  4) Save and exit
  5) Exit without saving
```

- **Add action** asks for a type (`command`, `file_create`, `file_modify` or `file_delete`) and a payload as one line of JSON, for example `{"command":"echo added","cwd":"."}`.
- **Remove action** and **View action details** ask for the action number.
- **Save and exit** writes the file back in the format it was found in. **Exit without saving** discards your changes.

There is no menu entry to change an existing action. Remove it and add a corrected one. New actions are added at the end of the list.
