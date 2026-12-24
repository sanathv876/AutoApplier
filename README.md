# AutoApplier

A [Claude Code](https://claude.com/claude-code) skill that applies to internships listed in a Google Sheet. You give it row numbers, and for each row it opens the job's application link on the company's website in Chrome, fills in and submits the application using your resume and saved answers, then records the result in the sheet. Given several rows, it works on a few applications at once, each in its own Chrome tab.

```
/ia 42
/ia 40-45
/ia 40,42,50-52
/ia 40-60 x5
```

## Requirements

- Claude Code with these connected:
  - **Google Sheets** (to read the rows and write back Status and Notes)
  - **Claude in Chrome** (to fill in the applications)
- A Google Sheet with one job per row and a header row at the top. Your sheet can use any layout. The skill finds what it needs by its headers:
  - the company and the role
  - the link to the job's application page on the company's website
  - a status (it reads "Not applied" and writes "Applied" or "Ignored")
  - notes
  - optionally, whether the job needs an advanced degree

  If your headers aren't obvious, list them in `answers.md`. The skill ignores any other information in the sheet.

## Install

1. Clone the repo into your Claude skills folder. The folder must be named `ia`, because the folder name is what gives you the `/ia` command:
   ```sh
   git clone https://github.com/sanathv876/AutoApplier.git ~/.claude/skills/ia
   ```
2. Create your private answers file from the template:
   ```sh
   cp ~/.claude/skills/ia/answers.example.md ~/.claude/skills/ia/answers.md
   ```
3. Fill in `answers.md`:
   - your spreadsheet ID, the tab's name and numeric sheetId (the `gid=` number in the sheet's URL), and your header names if the skill can't match them on its own
   - the path to your resume PDF, and the folder your transcript is in
   - your answers to common application questions, plus any eligibility notes

   `answers.md` is listed in `.gitignore`, so it won't be committed.

## Usage

Run `/ia <rows>` in Claude Code. Rows can be one number (`42`), a range (`40-45`), or a list (`40,42,50-52`). Row 1 is the header row.

Add `xN` to set how many applications run at once: 3 by default, 5 at most, and `x1` for one at a time. Each one runs in its own subagent, so higher numbers use up your Claude usage faster. Two jobs at the same company never run at the same time.

For each row, the skill:

1. **Skips the row** if its Status isn't "Not applied", if it's marked Duplicate or Inactive, or if a requirement of the job conflicts with your answers (academic level, work authorization and so on). It marks those `Ignored` with the reason and moves on without asking.
2. **Opens the job's application link** on the company's website. If the site shows you've already applied, it doesn't apply again. A row with no link is skipped.
3. **Checks the posting.** A closed posting is set to `Ignored`, with `Inactive` as the reason. One whose requirements conflict with your answers is set to `Ignored`, with the reason.
4. **Applies.** It fills in the form from your resume and `answers.md`, uploads your resume, checks for errors, and submits.
5. **Records the result.** Only after the submission is confirmed, it sets Status to `Applied` and adds the date and site to Notes.

At the end it reports a table showing what happened to each row.

### When it stops for you

Some steps need you. That application waits in its open tab while the others carry on. The skill tells you about sign-ins, codes and CAPTCHAs right away, and saves unanswered questions for one batch at the end:

- required questions that `answers.md` doesn't cover, such as essays or referrals
- creating an account or signing in on the company's site
- passwords, email or SMS verification codes, and CAPTCHAs
- payments of any kind

It never types a password, and it never claims skills or experience that aren't on your resume.
