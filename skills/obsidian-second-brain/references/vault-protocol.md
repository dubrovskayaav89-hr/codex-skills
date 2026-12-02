# Vault protocol

## Fixed layout

```text
00 System/
  Dashboard.md
  Templates/
10 Projects/
  <project-slug>/
    Project.md
20 Sessions/
  YYYY/
    YYYY-MM/
      YYYY-MM-DD HHmm - <short-title>.md
30 Knowledge/
90 Archive/
```

Use lowercase ASCII kebab-case for `<project-slug>`. Keep the displayed project name in the note title and properties. If there is no stable project context, use project slug `general`.

## Finding existing context

1. Search `10 Projects/**/Project.md` by repository/workspace path, project name, aliases, and user goal.
2. Search recent `20 Sessions` notes for the same project and unfinished `next_action`.
3. Reuse a match when its outcome and workspace agree. Otherwise create a new project slug; add a numeric suffix only on collision.
4. Never rename or move existing notes merely to normalize them unless the user asks.

## Project note

Use this shape and retain sections even when temporarily empty:

```markdown
---
type: project
project: Human-readable project name
status: active
current_stage: planning
created: YYYY-MM-DD
updated: YYYY-MM-DDTHH:mm:ss+03:00
workspace: C:\\absolute\\path
tags:
  - codex/project
---

# Project name

## Objective

The stable outcome and acceptance criteria.

## Original plan

- [ ] Stage 1 — observable result
- [ ] Stage 2 — observable result

## Current state

- Current stage: Stage 1
- Next action: one concrete action
- Blockers: none

## Decisions

- YYYY-MM-DD — Decision and short rationale. Source: [[session note]].

## Risks and open questions

- None.

## Sessions

- [[session note]] — short outcome/status

## Deliverables

- Description — `C:\absolute\path`
```

Allowed project statuses: `planned`, `active`, `blocked`, `paused`, `completed`, `cancelled`, `archived`.

Do not rewrite the original plan after work begins. Mark items complete and add clearly labeled amendments beneath it with date and reason.

## Session note

```markdown
---
type: codex-session
session_id: stable-id-if-known
project: "[[Project]]"
status: active
current_stage: planning
created: YYYY-MM-DDTHH:mm:ss+03:00
updated: YYYY-MM-DDTHH:mm:ss+03:00
workspace: C:\\absolute\\path
tags:
  - codex/session
---

# Short session title

## User request

Faithful concise restatement; preserve material constraints.

## Initial plan

- [ ] Step 1 — expected result
- [ ] Step 2 — expected result

## Current state

- Current stage: planning
- Next action: concrete next action
- Blockers: none

## Work log

- HH:mm — Action and observable result/evidence.

## Errors and resolutions

### Short error name

- Symptom: what failed.
- Cause: confirmed cause, or `not confirmed`.
- Attempts: only materially useful failed attempts.
- Resolution: what fixed or contained it.
- Prevention: reusable lesson, when warranted.

## Decisions

- Decision — rationale and consequence.

## Verification

- Check performed — result.

## Artifacts

- Description — `C:\absolute\path` or URL.

## Handoff

- Outcome: concise result.
- Remaining: none, or explicit unfinished work.
- Next action: none, or one concrete action.
```

Allowed session statuses: `active`, `blocked`, `completed`, `cancelled`.

## Update rules

- Use local time with an explicit offset. Use the offset configured by the user. The examples use `+03:00`.
- Append chronological work-log and error entries. Edit current-state fields in place.
- When a plan changes, preserve the original and add `Plan amendment — YYYY-MM-DD` with rationale.
- Mark a session `completed` only after requested work and proportionate verification are complete. `blocked` requires a real dependency or missing authority, not mere difficulty.
- On completion, set project status to `completed` only if the project outcome as a whole is finished; otherwise keep it `active` and advance `current_stage`/`next_action`.
- Promote a lesson to `30 Knowledge` only when it is reusable beyond one session. Link the source session and affected project.
- Archive only on explicit request or when an existing vault convention clearly requires it.

## Dashboard maintenance

Keep `00 System/Dashboard.md` lightweight. Add links for newly created active projects and remove a project from the active list only when it is completed, cancelled, or archived. Do not rebuild user-customized dashboard sections.

## Privacy and noise controls

- Redact secrets as `[REDACTED]`; prefer noting that a credential was configured without recording its value.
- Summarize logs; never paste large command outputs when a one-line result and artifact link suffice.
- Do not record speculative diagnoses as facts.
- Do not create a session note for the act of maintaining the vault itself unless vault design/maintenance is the user's actual task.
