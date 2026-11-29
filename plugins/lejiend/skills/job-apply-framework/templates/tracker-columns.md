# Tracker columns

Used in step 07 Google Sheet. One row per job. The sheet is named `Job Applications` unless the user says otherwise.

Header row, in this order:

```
Date,Company,Role,Location,Channel,Job link,Fit score,Gaps,Status,Resume file,Cover letter file,Follow-up date,Notes
```

| Column | What goes in it |
| --- | --- |
| Date | Day the job was processed, `YYYY-MM-DD`, user's local time |
| Company | Employer name |
| Role | Job title as written in the ad |
| Location | City and work arrangement |
| Channel | `LinkedIn`, `MauKerja` or `Company site` |
| Job link | The link the user gave, or blank if they pasted text |
| Fit score | Percentage from step 02 |
| Gaps | Short list from step 02, or `none` |
| Status | `Submitted`, `Skipped`, `Not submitted`, then later `Interview`, `Offer`, `Rejected` |
| Resume file | Path or link to the tailored resume |
| Cover letter file | Path or link to the cover letter |
| Follow-up date | One week after submitting, unless the ad gives a date |
| Notes | Anything the user will need later, such as the salary stated or the contact name |

Rules:

- `Status` is `Submitted` only after the user confirms it in step 06.
- If the sheet already exists with different columns, follow that sheet as it is. Do not restructure it.
- Never overwrite an existing row. Add a new one, or update only the `Status` and `Notes` of the row for the same job.
