---
description: How to report a vulnerability in ExecuTrace, how advisories are handled, and the Security Hall of Fame.
---

# Security Policy

## Report a vulnerability

Do not open a public issue. Use either channel:

- Email **support@w4nn4d13.in**.
- Open a [private security advisory](https://github.com/0x5t4l1n/ExecuTrace/security/advisories/new) on GitHub. Private vulnerability reporting is enabled for the repository.

Include:

- A clear description of the vulnerability.
- Steps to reproduce it.
- A proof of concept, if you have one.
- The impact you observed.
- The affected versions or components.

## How advisories are handled

1. A private report is received.
2. The report is triaged and its severity assessed.
3. A patch is developed and reviewed.
4. A coordinated release is made.
5. A public advisory is published with attribution.

| Severity | Meaning in this project |
| --- | --- |
| Critical | Remote execution, full compromise |
| High | Privilege escalation, data exposure |
| Medium | Significant abuse with constraints |
| Low | Limited impact |

An advisory lists the title, affected versions, severity, a technical summary, reproduction steps, mitigation, the fixed version and credits.

## Security Hall of Fame

Researchers who responsibly disclose a verified vulnerability are credited here.

| Researcher | Report | Date |
| --- | --- | --- |
| No entries yet | The first verified report will be listed here. | n/a |

## Behavior that is documented, not a vulnerability

These are described in [Safety and Privacy](safety.md) and [Replaying](replaying.md): replay runs the shell commands stored in a workflow, workflow files hold recorded file contents, and the redaction filter only covers a small set of patterns.
