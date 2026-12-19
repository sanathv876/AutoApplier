---
name: ia
description: Apply to the internships in given rows of the user's internship spreadsheet, using the company's application link and the user's resume, then record each result in the sheet. Invoked as /ia <rows>, where rows is a row number, a range like 40-45, or a comma list like 40,42,50-52.
argument-hint: "<row | start-end | list, e.g. 40-45,50>"
disable-model-invocation: true
---

# ia — apply to internships from spreadsheet rows

Rows: $ARGUMENTS

If no rows were given, ask the user for them and stop until they answer.

## Private answers file

Before anything else, read `~/.claude/skills/ia/answers.md`. It holds the spreadsheet ID, the tab's sheetId, the resume and transcript paths, the user's answers to common application questions, and their eligibility notes. Everything below that says "from answers.md" comes from there.
If the file is missing, tell the user to copy `answers.example.md` to `~/.claude/skills/ia/answers.md` and fill it in, then stop.

## Parsing the rows

Accept a single row (`42`), an inclusive range (`40-45`, also `40 to 45` or `40..45`), or a comma/space separated mix (`40,42, 50-52`). Expand it into a sorted list of unique row numbers. Row 1 is the header: drop it. If a range is reversed (`45-40`), treat it as `40-45`. If the input can't be parsed, ask the user and stop.

## Running over several rows

- Read the resume once. Read the header row (row 1) of the tab and find the fields listed under "Spreadsheet" below. Then read all the requested rows in one Sheets call (from the first to the last requested row, every used column, then keep only the requested rows).
- Before applying, show the user a short list of the rows: row, company, role, status, and whether it will be skipped (and why) per step 1. Then go on without waiting for confirmation, unless a row needs a decision; collect those decisions in one question up front. A row whose requirements conflict with answers.md never needs a decision: skip it without asking (step 1).
- Process the rows one at a time, in order, running Steps 2–6 for each. A row that stops (skipped, inactive, already applied, failed submission) never stops the run: record what happened and move to the next row.
- When a row needs the user mid-application (a required question not covered by answers.md, an account password, a verification code, a CAPTCHA), ask and wait, then continue that row and the rest of the run.
- Write each row's sheet update as soon as that row is done, not at the end, so a long run that is interrupted still records its progress.
- Re-read a row's Status right before writing it, in case it changed during the run.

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

1. **Check the row** (already read above). Skip it, without applying, if any of these is true:
   - Status is anything other than "Not applied".
   - Notes say "Duplicate" or "Inactive".
   - The job's requirements conflict with answers.md, for example an academic level the user doesn't have (the degree-requirement field or the posting asks for a degree beyond the user's), work authorization or sponsorship, citizenship, clearance, residency, a specific school or program, or class standing. Don't ask the user: set Status to `Ignored` and Notes to `Ignored <MM/DD/YYYY>; <reason>`, keeping any existing note after "; ", and move to the next row right away. If answers.md says to apply anyway in a given case (for example a graduation-window rule), that is not a conflict: apply as normal.

2. **Open the company's application link** in a new tab with Claude in Chrome. Load the chrome browser tools in one ToolSearch call first.
   - If the row has no application link, skip it and note it for the final report.
   - If the company's site already shows that the user has applied to this job, do not apply again. Note it for the final report, where you ask whether to mark those rows Applied, and move on.

3. **Check whether the job is active.** It is inactive if the company's application page says it is closed, no longer available, not found, or no longer accepting applications.
   - If inactive: set Notes to `Inactive`, adding it after any existing note with "; ". Leave Status unchanged. Close the tab and move to the next row.

   - **A requirement on the posting conflicts with answers.md** (the same check as in step 1, for requirements that only show up on the posting): don't ask and don't apply. Set Status to `Ignored` and Notes to `Ignored <MM/DD/YYYY>; <reason>`, keeping any existing note after "; ". Close the tab and move to the next row right away.

4. **Apply** on the company's application page.
   - Fill in every field from the resume and answers.md. If the page offers to fill fields by parsing the uploaded resume, check every field it filled and correct anything that conflicts with answers.md or the resume.
   - Upload the resume PDF when there's a resume upload.
   - Enter only what is true from the resume and answers.md. Never add skills, experience, certifications or coursework that aren't on the resume, even if the site suggests them.
   - Leave optional marketing / newsletter / talent-community opt-ins unchecked.
   - **Stop and ask the user, in one batched question, for any required answer not covered by answers.md**, for example transcripts, referral, travel, essay or short-answer questions. Don't guess these.
   - **Accounts:** when a site needs an account to apply (e.g. Workday), ask the user to create the account or sign in in that tab, and wait. Never type a password yourself. If the site asks the user to verify their email, wait for them to click the link and sign in, then continue the application.
   - **"Verify you are human" questions** (count letters, simple puzzles) count as CAPTCHAs: never answer or touch them; ask the user to set them in the tab.
   - **WOTC / tax-credit questionnaire required** (e.g. a Workday "Take Assessment" step that sends you to an external Work Opportunity Tax Credit site and blocks the application until it's done): don't fill it and don't submit. Abandon the application, re-read the row to confirm it is the right company and role, then delete that row from the tab (Sheets `deleteDimension` on the tab sheetId from answers.md). Rows below shift up by one: re-map the remaining row numbers before continuing, and list the deleted row in the final report.
   - **Hand these to the user and wait:** creating an account or signing in, any password you'd have to type, email or SMS verification codes, CAPTCHAs, and payments of any kind.
   - Before clicking the final Submit, check that the form shows no errors. Then submit.

5. **Confirm and record.** After submitting, check for a confirmation message or an application status page. Only if submission is confirmed:
   - Set Status to `Applied`.
   - Set Notes to `Applied <MM/DD/YYYY> via <site>`, plus any requisition ID or status shown, keeping any existing note before it with "; ".
   If you can't confirm the submission went through, don't change the sheet; note what you saw for the final report and move on.

6. **Close the tab** you opened for this row, then go to the next row.

## Final report

After the last row, report once, as a short table: row, company, role, result (Applied / Skipped: reason / Inactive / Already applied / No apply link / Not confirmed), and what changed in the sheet. Below it, list any answers you used beyond those in answers.md, and any open questions (such as whether to mark already-applied rows as Applied).
