# Install Texas PIA Agent

These are documented installation routes. Hands-on installation in every named product has not been verified. Account settings and interfaces can vary.

## Claude

Download `texas-pia-agent-1.1.zip` from the release. Keep the `texas-pia-agent` folder inside the ZIP. Claude's current help describes Plugins → Add → Upload plugin; older interfaces use Customize → Skills → Create skill → Upload a skill. Enable the uploaded skill and ask it to identify the references it can read.

[Official Claude installation guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Official packaging guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

## Claude Code

Extract the complete `texas-pia-agent` folder into `.claude/skills/` in your project, or `~/.claude/skills/` for personal use. Invoke `/texas-pia-agent`. Keep the references beside `SKILL.md`.

[Official Claude Code guide](https://code.claude.com/docs/en/skills)

## Codex

Extract the complete folder into `.agents/skills/` in your project, or `~/.agents/skills/` for personal use. In a new session, invoke `$texas-pia-agent` or use the skill picker. From this repository, the source folder to copy is `skills/texas-pia-agent/`.

[OpenAI skills guide](https://developers.openai.com/codex/skills) · [Documented agent directories](https://developers.openai.com/api/reference/cli)

## ChatGPT

Where your account and workspace support uploaded skills, use Plugins → Skills → Add → Upload from your computer and follow its current format requirements. Availability differs by product and workspace. The separate `texas-pia-agent-openai-1.1-beta.2.zip` is a plugin package, not an approved directory entry; plugin submission and review are a separate process.

[ChatGPT skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [OpenAI plugin submission](https://developers.openai.com/plugins/deploy/submission)

## Grok/Grokbot and other assistants

Native installation has not been verified. If the assistant accepts Markdown files, attach `texas-pia-agent-reading-copy-1.1.md` and ask it to read the instructions and relevant references. Confirm what it can access. This fallback does not guarantee persistent knowledge, automatic activation, or reminders.

## First prompt

> Use Texas PIA Agent to help me investigate [specific question]. List the skill files or sections you can read. Check the public sources I provide before drafting a focused request for existing records. State missing facts and deadline assumptions. Give me a draft to review. Do not send messages, accept fees, or agree to exclusions. Keep unverified legal claims out of send-ready text.

## Updates

Record the version you installed. Replace the complete folder or follow your product's supported update process for a new release. Your investigation records belong outside the skill folder. Downloaded copies do not automatically receive legal or workflow updates.
