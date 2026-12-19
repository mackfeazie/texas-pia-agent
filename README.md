# Texas PIA Agent

An Agents of Change resource from Arclight Action for people using AI to work with Texas public records.

The skill helps an assistant check public sources, draft focused requests for existing records, organize deadlines, review estimates, answer agency correspondence, and compare released files with the original request. A person reviews and sends every request, payment, consent, complaint, and other external communication.

**Public beta:** source version 1.1, distribution `1.1.0-beta.2`, released December 19, 2026.

**[Read the guide](https://www.arclightaction.com/agents/skills/texas-pia-agent) · [Download and release notes](https://github.com/mackfeazie/texas-pia-agent/releases/tag/v1.1.0-beta.2) · [Installation](INSTALL.md)**

## What is included

- [Main skill](skills/texas-pia-agent/SKILL.md)
- [Law, deadlines, costs, and ledger format](skills/texas-pia-agent/references/law-and-deadlines.md)
- [Agency-response playbook](skills/texas-pia-agent/references/pushback-playbook.md)
- [Request and reply templates](skills/texas-pia-agent/references/templates.md)
- [Case-law notes](skills/texas-pia-agent/references/case-law.md)
- [Field observations](skills/texas-pia-agent/references/field-notes.md)
- [Source changelog](skills/texas-pia-agent/CHANGELOG.md)

## Choose a download

The [release](https://github.com/mackfeazie/texas-pia-agent/releases/tag/v1.1.0-beta.2) includes:

| File | Use |
|---|---|
| `texas-pia-agent-1.1.zip` | Standard skill folder, including references and attribution; upload to Claude's supported skill interface or extract for a skill-capable assistant. |
| `texas-pia-agent-openai-1.1-beta.2.zip` | Skills-only OpenAI plugin package. Prepared for local testing and directory submission; not an approved public directory listing. |
| `texas-pia-agent-reading-copy-1.1.md` | Combined reading copy for an assistant that accepts Markdown attachments. This does not provide native skill activation or scheduled reminders. |
| `SHA256SUMS.txt` | Checksums for these release files. |

No API keys, account connections, executable scripts, or live request records are included in the skill.

## Start with a specific question

> Use Texas PIA Agent to help determine whether a city received the reports required by a contractor's agreement. Identify the records needed to test that question, check the public material I provide, and draft a focused request for my review. State any missing inputs and deadline assumptions. Do not send or agree to anything.

## Validation and limits

The v1.1 instruction body was exercised in twelve fictional scenarios by two independent Codex agents. Review found the targeted behaviors satisfied. Packaging and reference checks are separate from those scenario results. See [validation details](VALIDATION.md).

Native installation in Claude, ChatGPT's uploaded-skill interface, and Grok/Grokbot has not been verified in this release. Do not interpret a standard-compatible package as a guarantee of identical behavior across products. Directory review is pending; no provider endorsement is claimed.

This is not legal advice or a substitute for an attorney. Check current primary authorities before sending legal citations or relying on deadlines. Case-law notes include summaries and later-law flags; this release is not a comprehensive legal audit. Federal FOIA questions are routed to federal resources rather than handled with Texas deadlines. Field notes describe one requester's experience.

## Reuse and contribute

Original instructional text and templates are available under [CC BY 4.0](LICENSE), with [attribution details](NOTICE.md). You may share and adapt them with credit, a license link, and notice of changes. See [contribution guidance](CONTRIBUTING.md) before opening an issue or proposing a correction.
