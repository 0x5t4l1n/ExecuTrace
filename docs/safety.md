---
description: What ExecuTrace records, which secrets its redaction filter catches and which it misses, and how to handle workflow files safely.
---

# Safety and Privacy

ExecuTrace stores commands and file contents on disk and can run them again. Treat a workflow file like a script that may contain secrets.

## What gets recorded

| Source | What is stored |
| --- | --- |
| Shell history | Every line added to `~/.bash_history` or `~/.zsh_history` after `record`, from any terminal that writes to that file. |
| Files under `--root` | The full content of each created or modified file, base64 encoded, and the path of each deleted file. |

Nothing is sent anywhere. The code has no network imports and no third-party dependencies. Workflows are plain files in your storage directory.

## What the redaction filter does

Before a command is saved, ExecuTrace replaces the value in five patterns with `<REDACTED>`. Matching is case-insensitive and the value runs to the next whitespace.

| Pattern | Example before | After |
| --- | --- | --- |
| `api_key` or `api-key`, then `=` or `:` | `API_KEY=abc123` | `API_KEY=<REDACTED>` |
| `token` then `=` or `:` | `token=abc123` | `token=<REDACTED>` |
| `password` then `=` or `:` | `password=abc123` | `password=<REDACTED>` |
| `secret` then `=` or `:` | `secret=abc123` | `secret=<REDACTED>` |
| `Authorization: Bearer` then a value | `Authorization: Bearer abc123` | `Authorization: Bearer <REDACTED>` |

## What it does not catch

Tested against nine example commands, the filter changed only the `API_KEY=` and `Authorization: Bearer` ones. These were saved unredacted:

```text
mysql --password hunter2 db
mysql -phunter2 db
curl -u admin:S3cret https://example.com
export AWS_SECRET_ACCESS_KEY=abc123
export MYSQL_PWD=hunter2
git clone https://user:tok3n@github.com/org/repo.git
sshpass -p hunter2 ssh host
```

The filter needs the word to be followed directly by `=` or `:`. A flag followed by a space, a short flag, credentials inside a URL, and variable names such as `AWS_SECRET_ACCESS_KEY` or `MYSQL_PWD` all slip through.

!!! warning "File contents are never redacted"
    The filter only touches command text. A `.env` file or a private key created during a recording is stored in full in the workflow.

## Recommendations

- Open the saved JSON and search it for credentials before you share or commit it.
- Keep secrets out of command lines while recording. Read them from the environment or a prompt instead.
- Point `--root` at a narrow project folder so unrelated files are not hashed or stored.
- Store workflow directories with the same permissions you use for shell history.
- Redacted commands do not replay as recorded, because `<REDACTED>` is read by the shell as redirection. Edit them first.

## Replaying someone else's workflow

Replay runs every `command` through the system shell and writes or deletes files named in the workflow. Run `exectrace replay NAME --explain --dry-run` and read the output before the first real run. See [Replaying](replaying.md).

## Reporting a vulnerability

See [Security Policy](security.md).
