---
name: obsidian-second-brain
description: Maintain the user's Codex plans, project state, session work logs, errors, decisions, and reusable knowledge in one configured Obsidian vault. Apply automatically to substantive multi-step Codex work, project work, implementation, investigations, and task tracking; skip casual Q&A and trivial one-step requests unless the user asks to record them.
---

# Obsidian Second Brain

Use the vault as durable memory for work performed in Codex. Use the vault path configured by the user. Example:

`C:\path\to\your-vault`

Read [references/vault-protocol.md](references/vault-protocol.md) before the first vault write in a turn.

## Local Obsidian integration

- Use the global MCP server `obsidian` for vault search, listing, reading, and scoped content edits when it is available in the current Codex session. Use absolute paths within the single vault above. Read the existing note before editing it and verify the resulting content after writing.
- For native Obsidian operations such as indexed search, properties, links, templates, and opening a note, use the official CLI with `vault=your-vault` as the first argument, for example `obsidian vault=your-vault search query=Dashboard`. If a terminal session has not picked up the PATH change, use `C:\Program Files\Obsidian\Obsidian.com`.
- If the MCP server or desktop CLI is temporarily unavailable, use ordinary local file tools against the exact vault path and continue the existing logging workflow. Coordinate concurrent edits by rereading the note before an update and keep the vault protocol as the source of truth for its structure.

## Operating contract

- At the start of substantive work, search the vault for the matching project and open session before creating anything. Resume existing notes when identity is clear; do not duplicate them.
- Create or update the project note with the original objective, initial plan, current stage, status, next action, decisions, risks, and links to sessions.
- Create one session note for each substantive Codex task/session. Record the user's request faithfully, the initial plan before implementation, progress by plan stage, concise work log, errors with attempted fixes and final resolution, verification, artifacts, and remaining work.
- Update notes at meaningful state transitions: plan established, stage completed or changed, important decision made, error diagnosed/resolved, verification completed, and handoff. Do not log every command or internal reasoning.
- Write factual summaries, observable evidence, and user-visible rationale. Never store hidden chain-of-thought, secrets, credentials, tokens, raw environment dumps, or unnecessary personal data.
- Use Obsidian `[[wikilinks]]`, ISO dates, and YAML properties defined in the protocol. Preserve user-authored content and unknown properties.
- Treat external repositories and task files as authoritative for code; the vault records intent, state, evidence, and knowledge. Link to artifacts with absolute paths when useful.
- Before finishing a substantive turn, reconcile the session and project notes so `current_stage`, `status`, `next_action`, completed plan items, errors, verification, and `updated` reflect reality.
- If a vault write fails, continue the user's primary task when safe and report the logging failure in the final response. Never claim the vault was updated unless the files were actually written.

## Completion checks

Before reporting that logging is complete, reread the session and the matching
project after the final write. Verify that the session's status, plan and next
action reflect the actual outcome, and that the project links to that session.
When edits used a fallback, verify the same files under the configured vault path.
A tool response confirming a write is evidence of the operation; use the
reread to verify the resulting content.

## Scope decisions

- A new user goal within an existing project normally gets a new session note linked to the same project.
- A distinct outcome, repository, or long-lived initiative gets its own project note.
- A short answer, translation, greeting, or isolated lookup is not logged by default.
- When the user explicitly asks to remember, document, track, or exclude something, follow that request even if it differs from the default threshold.
