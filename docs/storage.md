---
description: Where ExecuTrace keeps workflows and state, how --path and EXECTRACE_HOME interact, the JSON and XML formats, and the Python storage API.
---

# Storage

## Directory layout

ExecuTrace stores everything under one base directory. It is `~/.exectrace` unless the `EXECTRACE_HOME` environment variable points somewhere else.

```text
~/.exectrace/
├── workflows/
│   ├── setup.json
│   └── web.xml
└── state/
    ├── active_recording.json
    └── replay_state_setup.json
```

| File | Written by | Purpose |
| --- | --- | --- |
| `workflows/NAME.json` or `.xml` | `stop`, `edit` | The saved workflow. |
| `state/active_recording.json` | `record` | The history line number and file snapshot taken at the start. Removed by `stop`. |
| `state/replay_state_NAME.json` | `replay --smart` | The hashes of finished actions. |

Workflow names become file names, so use plain names such as `setup` or `deploy-staging`, without slashes.

## `--path` and `EXECTRACE_HOME` { #path-and-exectrace-home }

Only `exectrace record` accepts `--path`, and it treats the value as the **base directory**, so workflows land in `PATH/workflows/` and state in `PATH/state/`. Every other command has no `--path` option and uses `EXECTRACE_HOME` or `~/.exectrace`.

So that `stop`, `list`, `replay`, `edit` and `delete` can find what `record` saved, use one of these:

```bash
# Option 1: record into the default base directory
exectrace record setup --format json --path ~/.exectrace

# Option 2: use a custom base directory everywhere
export EXECTRACE_HOME=~/team-workflows
exectrace record setup --format json --path "$EXECTRACE_HOME"
```

Do not accept the prompt's default of `~/.exectrace/workflows`. It is used as a base directory, so the data ends up in `~/.exectrace/workflows/workflows/` and `stop` cannot find the recording.

## Formats

| Format | Written by `record` and `stop` | Read by `list`, `replay`, `edit`, `delete` |
| --- | --- | --- |
| JSON | Yes | Yes |
| XML | No, not in 1.0.2 | Yes |

`--format xml` is accepted by `record`, but `stop` creates its own storage with the default format, so the saved workflow is JSON. To get an XML file, save it from Python:

```python
from exectrace import Workflow
from exectrace.storage.xml_storage import XmlStorage

wf = Workflow(name="x")
wf.add_action("command", {"command": "echo from-xml", "cwd": "."})
XmlStorage().save_workflow(wf)   # ~/.exectrace/workflows/x.xml
```

`exectrace list` then shows `x [xml]` and `exectrace replay x` runs it. When a name exists in both formats, `replay` and `edit` use the JSON file.

## Python API

The package exports `Workflow` and `Action`. Storage classes live in `exectrace.storage.json_storage` and `exectrace.storage.xml_storage`, and `exectrace.core.editor.WorkflowEditor` loads, saves and removes actions programmatically.

```python
from exectrace import Workflow
from exectrace.storage.json_storage import JsonStorage

store = JsonStorage()                 # honors EXECTRACE_HOME
wf = store.load_workflow("setup")
print(len(wf.actions), "actions")
```
