---
description: Install ExecuTrace from PyPI or from source, check the Python version, and confirm the exectrace command works.
---

# Installation

## Requirements

- Python 3.9 or newer.
- A bash or zsh history file (`~/.bash_history` or `~/.zsh_history`) if you want commands recorded. Without one, ExecuTrace still records file changes.
- The project README lists Linux and macOS as the supported platforms.

The package has no third-party dependencies.

## From PyPI

The package name is `exectrace-workflow` and the command it installs is `exectrace`.

```bash
pip install exectrace-workflow
exectrace --help
```

You can also run it as a module:

```bash
python -m exectrace --help
```

## From source

```bash
git clone https://github.com/0x5t4l1n/ExecuTrace.git
cd ExecuTrace
python -m venv .venv
source .venv/bin/activate
pip install -e .
exectrace --help
```

## Check what you installed

```bash
pip show exectrace-workflow
```

The current version in `pyproject.toml` is 1.0.2.

## Next step

Go to the [Quickstart](quickstart.md). It includes a required `--path` option that the plain `exectrace record name` command in the README does not show.
