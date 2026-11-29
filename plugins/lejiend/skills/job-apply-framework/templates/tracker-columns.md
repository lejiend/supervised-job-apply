# Tracker columns

Used in step 07 Google Sheet. One row per job. The sheet is named `Job Applications` unless the user says otherwise.

The tracker sheet uses exactly these 13 columns, in this order, as the header row:

```
Date | Company | Role | Location | Channel | Job link | Fit score | Gaps | Status | Resume file | Cover letter file | Follow-up date | Notes
```

For a CSV import:

```
Date,Company,Role,Location,Channel,Job link,Fit score,Gaps,Status,Resume file,Cover letter file,Follow-up date,Notes
```

| Column | What goes in it |
| --- | --- |
| Date | Day the job was processed, `YYYY-MM-DD`, user's local time |
| Company | Employer name |
| Role | Job title as written in the ad |
| Location | City and work arrangement |
| Channel | `LinkedIn`, `MauKerja`, `Company site` or `Email` |
| Job link | The link the user gave, or blank if they pasted text |
| Fit score | Percentage from step 02 |
| Gaps | What the job asks for that the user does not have yet, from step 02. One skill or requirement each, in the job ad's words, separated by commas: `Power BI, dbt`. A partial is written `Python (partial)`. `none` when there is no gap |
| Status | `Submitted`, `Not submitted` or `Skipped`, then later `Interview`, `Offer`, `Rejected` |
| Resume file | Path or link to the tailored resume |
| Cover letter file | Path or link to the cover letter |
| Follow-up date | `YYYY-MM-DD`. One week after submitting, unless the ad gives a date |
| Notes | The stated salary, the exact answers entered on the form and the path of the CV. For `Not submitted` and `Skipped`, the reason |

Rules:

- When the sheet does not exist, create it with this header row and nothing else.
- When it exists with this header, append one row per job. Never reorder, rename or add columns.
- When it exists with a different header, follow that sheet as it is and tell the user it differs from the template.
- `Date` and `Follow-up date` are `YYYY-MM-DD`. `Fit score` is a percentage. `Channel` is `LinkedIn`, `MauKerja`, `Company site` or `Email`.
- `Status` is `Submitted` only after the site confirms it. Otherwise it is `Not submitted` or `Skipped`, with the reason in `Notes`.
- `Notes` holds the stated salary and the exact answers entered on the form.
- `Gaps` is filled in for every job. It tells the user what knowledge to prepare. Use the same name for the same skill in every row, so `status` can rank the gaps by how many jobs asked for them.
- Never overwrite an existing row. Add a new one, or update only the `Status` and `Notes` of the row for the same job.
