# Apply channels

Used in step 05 Apply. Three channels, three levels of help. On all three, the user signs in themself and the user presses the final submit in step 06.

Work at a human pace: one application at a time. If a site shows a CAPTCHA, a bot check, a login wall or a rate limit, stop and hand over to the user. Do not try to get around it.

## LinkedIn: Claude prepares, you click

Claude does not click, type or upload on LinkedIn. The user does.

Claude prepares a single pack in the chat:

1. The resume and cover letter file paths, ready to upload.
2. An answer for every question the application is likely to ask: contact details, years of experience per skill, work authorisation, notice period, expected salary, and any free-text question. Each answer comes from the career bank or the user's words. Unknown answers are marked as questions for the user.
3. A short note for the hiring contact, only if the user asks for one.

The user opens the job, clicks through the application, copies in the answers and uploads the files. If the user shares a question that was not in the pack, Claude drafts the answer.

## MauKerja: Claude fills, you check

Claude fills the form fields in the browser. The user checks every field.

1. Confirm the user is signed in and the right job is open.
2. Fill each field from the career bank and the approved resume. Upload the approved resume where the form asks for one.
3. Leave sensitive fields for the user (see the ground rules in `SKILL.md`). Ask for any answer that is not known.
4. Stop before the submit control.
5. List every field and the value entered, and mark the fields left empty for the user.
6. The user checks each one, corrects anything wrong, and submits in step 06.

## Company site: full assist

Claude works through the whole application, across every page. The user reviews the completed form.

1. Confirm the right job is open on the employer's own careers site. If an account is needed, the user creates it and signs in themself.
2. Go through each page: personal details, work history, education, screening questions, document upload.
3. Where the site parses the uploaded resume into fields, compare every parsed field with the resume and correct the ones it got wrong.
4. Answer screening questions only from the career bank or the user's words. Ask when unsure. Knockout questions are never guessed.
5. Leave sensitive fields, consent boxes and legal declarations for the user to read and tick.
6. Stop at the review page, before the final submit control.
7. Summarise every page: what was entered, what was left for the user, and anything that looked unusual.

## Any other channel

For a job board that is not listed, use the MauKerja level: Claude fills, the user checks. For an application by email, draft the email and attach nothing on the user's behalf: the user sends it.
