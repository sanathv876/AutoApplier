---
name: ia
description: Apply to the internships in given rows of the user's internship spreadsheet, using the company's application link and the user's resume, several at once in parallel, then record each result in the sheet. Invoked as /ia <rows> [xN], where rows is a row number, a range like 40-45, or a comma list like 40,42,50-52, and xN sets how many applications run at once (default 3).
argument-hint: "<row | start-end | list, e.g. 40-45,50> [xN at once, default x3]"
disable-model-invocation: true
---

# ia — apply to internships from spreadsheet rows

Rows: $ARGUMENTS

If no rows were given, ask the user for them and stop until they answer.

## Private answers file

Before anything else, read `~/.claude/skills/ia/answers.md`. It holds the spreadsheet ID, the tab's sheetId, the resume and transcript paths, the user's answers to common application questions, and their eligibility notes. Everything below that says "from answers.md" comes from there.
If the file is missing, tell the user to copy `answers.example.md` to `~/.claude/skills/ia/answers.md` and fill it in, then stop.

## Parsing the rows

First take out an optional `xN` token (`x4`, also `--parallel 4`): N is how many applications run at once. Default 3, minimum 1, maximum 5; if the user asks for more than 5, use 5 and say so. Everything else is the rows.

Accept a single row (`42`), an inclusive range (`40-45`, also `40 to 45` or `40..45`), or a comma/space separated mix (`40,42, 50-52`). Expand it into a sorted list of unique row numbers. Row 1 is the header: drop it. If a range is reversed (`45-40`), treat it as `40-45`. If the input can't be parsed, ask the user and stop.

## Roles

- **You are the coordinator.** You alone read and write the sheet, talk to the user, and start workers.
- **Workers** are subagents. Each fills in and submits one application in its own Chrome tab by following `~/.claude/skills/ia/worker.md`, then returns a result. Invoking /ia is the user's request to use subagents for this.
- With only one row to apply to, or with `x1`, don't start workers: follow `worker.md` yourself, one row at a time, in a tab of your own.

## Fixed inputs

- Spreadsheet: the Google Sheet ID and tab name from answers.md. Row 1 is the header row. Don't assume a fixed layout: find each field by its header, using the header names in answers.md if it lists them, otherwise the closest-matching header:
  - **Company** and **Role** (required)
  - **Application link**: the job's application page on the company's website (required)
  - **Status** (required)
  - **Notes** (required)
  - **Degree requirement**: whether the posting needs an advanced degree (optional)
  If a required field has no matching header, ask the user which header holds it, then stop until they answer. Ignore every other column.
  Status values used here: the not-applied value (`Not applied` unless answers.md names another), `Applied` and `Ignored`. If the Status cell has a dropdown, write only values it allows; if a value this skill needs isn't allowed, ask the user which one to use.
- Resume: the path from answers.md. Read it before filling the form, for education, experience and skills.
- Transcript (when a form asks for an unofficial transcript): as described in answers.md.
- Answers for every application: the list in answers.md. In addition:
  - Terms and conditions or application agreements that must be accepted to apply: accept them.
  - Final submit: submit.

## Steps

### 1. Read and check the rows

Read the resume once. Read the header row and find the fields above. Read all the requested rows in one Sheets call (from the first to the last requested row, every used column, then keep only the requested rows).

Skip a row, without applying, if any of these is true:
- Status is anything other than "Not applied".
- Notes say "Duplicate" or "Inactive".
- It has no application link. Note it for the final report.
- It has the same company and role, or the same application link, as another row in this run: keep the first and note the other for the final report.
- The row's requirements conflict with answers.md (for example an academic level the user doesn't have). Don't ask the user: record it as `INELIGIBLE` (step 4). If answers.md says to apply anyway in a given case (for example a graduation-window rule), that is not a conflict.

Show the user a short list: row, company, role, and whether it will be skipped (and why). Then go on without waiting for confirmation.

### 2. Start the workers

Load the tools you need (Sheets, SendMessage) in one ToolSearch call. Then:

- Queue the remaining rows in order. Keep up to N workers running; start the first N in one message, as background agents of type `general-purpose`.
- **One company at a time.** Never run two rows of the same company, or two links on the same employer's site, at once: they share a login and a draft application. Hold the later row until the earlier one is finished, and take the next row of a different company instead. A row that is waiting on the user counts as not finished.
- Each worker gets one row. Its prompt contains: the row number, company, role, application link and existing notes; an instruction to read `~/.claude/skills/ia/worker.md` first and follow it; and any answers the user has given during this run or that you know from memory and that aren't in answers.md.
- When a worker returns, record its result (step 4), then start the next queued row in the free slot. A worker that returned `NEEDS_USER` frees its slot too.

A row that stops never stops the run.

### 3. Handle rows that need the user

Workers can't talk to the user. They return `NEEDS_USER` with what they need and leave the tab open.

- **Sign-in, account creation, verification code, CAPTCHA, a password:** tell the user right away in one line of plain text: the row, the company, which tab, and what to do there. Don't use a blocking question while other workers are running or rows are queued.
- **Required questions not covered by answers.md, including essays and short answers:** don't interrupt. Collect them and ask at the end, once the queue is empty and no worker is running. Ask them together, grouped by row, with a draft for each essay built only from the resume and answers.md. Ask a question that several rows share only once.
- When the user has answered or finished in the tab, resume that row's worker with SendMessage, giving the answer, so it continues in the same tab. Resumed workers count toward N. If the worker can't be resumed, start a new one with the open tab's id and the answers.
- Never pass on a guess as the user's answer. If the user declines or doesn't answer, leave the row's Status unchanged and list it in the final report.

### 4. Record each result

Write a row's result as soon as its worker returns, not at the end, so an interrupted run still keeps its progress. Right before writing, re-read the row and check that its company and application link still match and its Status is still "Not applied". If the sheet was re-sorted, find the row again by its link; if the Status changed, don't overwrite it and note it for the final report.

Keep any existing note: put it after the new text for `Ignored`, and before the new text for the others, separated by "; ".

| Worker result | Sheet change |
|---|---|
| `APPLIED` (confirmation seen) | Status `Applied`; Notes `Applied <MM/DD/YYYY> via <site>`, plus any requisition ID or status shown |
| `INELIGIBLE` | Status `Ignored`; Notes `Ignored <MM/DD/YYYY>; <reason>` |
| `INACTIVE` | Status `Ignored`; Notes `Ignored <MM/DD/YYYY>; Inactive` |
| `ALREADY_APPLIED` | None. In the final report, ask whether to mark these rows Applied |
| `WOTC_REQUIRED` | Delete the row, but only at the very end (below) |
| `NOT_CONFIRMED` or `FAILED` | None. Report what the worker saw |
| `NEEDS_USER` | None yet (step 3) |

- **Never submit twice.** If a worker crashes, returns nothing usable, or returns `NOT_CONFIRMED`, it may already have submitted. Don't start that row again; treat it as `NOT_CONFIRMED` and tell the user to check their email or the site.
- **Row deletions come last.** Deleting shifts the rows below, which would break the row numbers of applications still running. After every other write is done, re-read each `WOTC_REQUIRED` row to confirm the company and role, then delete them from the bottom up (Sheets `deleteDimension` on the tab sheetId from answers.md).

## Final report

When no worker is running and nothing is waiting on the user, report once, as a short table: row, company, role, result (Applied / Skipped: reason / Ignored: reason / Inactive / Already applied / No apply link / Not confirmed / Failed / Waiting on you), and what changed in the sheet. Use the row numbers from the start of the run, and say so if rows were deleted. Below it, list any answers used beyond those in answers.md, and any open questions.
