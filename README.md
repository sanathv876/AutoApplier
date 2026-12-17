# AutoApplier

A [Claude Code](https://claude.com/claude-code) skill that applies to internships listed in a Google Sheet. You give it row numbers, and for each row it opens the job's application link on the company's website in Chrome, fills in and submits the application using your resume and saved answers, then records the result in the sheet.

```
/ia 42
/ia 40-45
/ia 40,42,50-52
```

## Requirements

- Claude Code with these connected:
  - **Google Sheets** (to read the rows and write back Status and Notes)
  - **Claude in Chrome** (to fill in the applications)
- A Google Sheet with a tab named **Internships** and these columns:

  | A | B | C | D | E | F | G | H | I | J | K |
  |---|---|---|---|---|---|---|---|---|---|---|
  | Company | Role | Category | Location | Apply Link | Age | FAANG+ | Adv. Degree | *(not used)* | Status | Notes |

  Apply Link (E) is the job's application page on the company's website.

  Status (J) should be a dropdown with these values: Not applied, Applied, Answered, Ignored, Interview, Offer, Accepted, Declined, Rejected.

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
   - your spreadsheet ID and the tab's numeric sheetId (the `gid=` number in the sheet's URL)
   - the path to your resume PDF, and the folder your transcript is in
   - your answers to common application questions, plus any eligibility notes

   `answers.md` is listed in `.gitignore`, so it won't be committed.

## Usage

Run `/ia <rows>` in Claude Code. Rows can be one number (`42`), a range (`40-45`), or a list (`40,42,50-52`). Row 1 is the header row.

For each row, the skill:

1. **Skips the row** if its Status isn't "Not applied", if it's marked Duplicate or Inactive, or if the posting needs an advanced degree (it asks you first).
2. **Opens the company's application link** (column E). If the site shows you've already applied, it doesn't apply again. A row with no link is skipped.
3. **Checks the posting.** A closed posting is marked `Inactive` in Notes. One you aren't eligible for is set to `Ignored`, with the reason.
4. **Applies.** It fills in the form from your resume and `answers.md`, uploads your resume, checks for errors, and submits.
5. **Records the result.** Only after the submission is confirmed, it sets Status to `Applied` and adds the date and site to Notes.

At the end it reports a table showing what happened to each row.

### When it stops for you

Some steps need you, so the skill pauses and asks:

- required questions that `answers.md` doesn't cover, such as essays or referrals
- creating an account or signing in on the company's site
- passwords, email or SMS verification codes, and CAPTCHAs
- payments of any kind

It never types a password, and it never claims skills or experience that aren't on your resume.
