# Apply channels

Used in step 05 Apply, and by `find`. All browser work runs in the Claude in Chrome extension. On every channel the user signs in themself.

What Claude does depends on the automation level saved in `Standing answers`:

| Level | On a job site |
| --- | --- |
| (a) Prepare only | Claude does not click, type or upload. It prepares a pack: both file paths, and an answer for every question the form is likely to ask. The user does the rest. |
| (b) Fill and stop | Claude fills the form and stops before the submit control. |
| (c) Submit after go-ahead | As (b), then Claude submits after the user's go-ahead in chat for that application. |
| (d) Scheduled run | As (b), then Claude submits under the standing approval, unless a skip condition applies. |

## Rules for every channel

- **Human pace.** One application at a time. If a site shows a CAPTCHA, a bot check, a login wall, a one-time code or a rate limit, stop and hand over to the user. Do not try to get around it.
- **Answers.** Every answer comes from the career bank or the standing answers. When a required answer is in neither, use the nearest assumption only where `SKILL.md` allows one, and record it in the tracker `Notes`. Otherwise skip the job or ask the user. Facts about the user and knockout questions are never assumed.
- **Corrections.** When the user corrects a match or an answer, such as "ten years covers the seven they ask for", save it in the career bank so it is not asked again.
- **Gaps: the default answer.** A gap always exists, so the answer for a skill the user does not have is set by default and is not asked each time: "Not yet, but willing to learn", with one related thing they have done. Never claim the skill, and never write as if it were easy.
- **Length.** When an answer is too long for the field, shorten it to fit and keep the facts. Do not cut it off mid-sentence.
- **Consent.** Tick only a consent that is required to apply and is about recruitment data, such as processing the application. Never tick marketing, newsletter, talent community, job alert or "follow company" boxes. Untick them when they come pre-ticked. If applying is impossible without a consent of another kind, skip the job and say why.
- **Sensitive fields.** IC or passport number, bank details, religion, marital status and health details are left for the user. Date of birth, gender, full name as on IC and salary figures are entered only when saved in the standing answers with permission to use them.
- **Read back by label.** After filling a page, read every field back by its label and compare it with the intended value. An element reference can shift while a page is being filled, so a value can land in the field next to the one meant. A wrong value is found only by reading the page again, not by trusting the fill result.
- **Open forms do not last.** A browser tab, and a half-filled form in it, can be gone by the time the user answers a question. When that happens, open the job again, upload the resume again and fill every field again. Never assume an earlier fill is still there: read the page.
- **Closest option.** When a list has no exact match, such as a field of study, pick the closest option and tell the user which one was picked and why.
- **Before submit.** Stop before the final submit control. List every field and the value entered, and mark the fields left for the user.
- **After submit.** Read the page. Record `Submitted` only when the site confirms it.
- **Offers after submit.** Sites use the confirmation page to offer something else: turn on "Open to work", update the profile from the resume, create an account, switch on job alerts. Decline or ignore all of them. They change the user's profile or account, and the user did not ask for that.

## LinkedIn Easy Apply

Search: open LinkedIn Jobs and use the search boxes for the role and the location, with the Easy Apply filter when the user wants only those jobs. The result cards rarely show a salary: when the user wants stated salaries first, the salary is found only by opening each ad, so open a few, at a human pace, and say how many were checked.

At level (a), Claude prepares and the user clicks. At levels (b), (c) and (d), Claude may fill the Easy Apply form in Chrome.

1. Confirm the user is signed in and the right job is open. Use Easy Apply only when the button says so. When it says "Apply" and leaves LinkedIn, the job is on a company site: follow that section.
2. Work through the pages one at a time: contact, resume, questions, review.
3. **Resume upload.** The file input does not exist on the page until "Upload resume" is clicked. Click it first, then give the file to the input that appears.
4. **Uploads are not kept.** A resume uploaded in an application that was not finished is gone the next time. Upload the tailored resume again on every application, and check that the selected file is the one for this job, not an older one LinkedIn offers.
5. **Pre-filled answers.** LinkedIn fills answers from old applications. Check every pre-filled answer against the standing answers and correct the ones that differ: years of experience, expected salary, notice period, work authorisation, phone and email.
6. Leave "Follow company" unticked. It is on the review page and is ticked by default.
7. Stop on the review page, before "Submit application". The review page says the employer also receives a copy of the user's LinkedIn profile: tell the user, because the profile may say something different from the tailored resume.
8. Most Easy Apply forms have no cover letter field. Say so in the field list, and keep the cover letter for a message to the recruiter if the user wants to send one.

## MauKerja

Search URL pattern, checked in November 2026:

| Search | URL |
| --- | --- |
| Keyword | `https://www.maukerja.my/en/jobsearch/<keyword-with-hyphens>-jobs`, for example `/en/jobsearch/data-analyst-jobs` |
| Location | `https://www.maukerja.my/en/jobsearch/jobs-in-<location-with-hyphens>`, for example `/en/jobsearch/jobs-in-kuala-lumpur` |
| A job | `https://www.maukerja.my/en/job/<id>-<title>` |

A keyword search also returns jobs that only share a word with the role: a search for a data role brings back data centre, electrical and data entry jobs. Judge each result by its title and ad, not by its place in the list.

Drop `/en` for the Malay pages. To combine a keyword with a location or a salary, use the search boxes and filters on the results page. If a pattern stops working, search from `https://www.maukerja.my/jobsearch`.

Applying:

1. Confirm the user is signed in and the right job is open.
2. **"Mohon" opens a full form**, not a one-click apply. Expect personal details, work history, education and questions. Go through every section.
3. **Uploading a resume re-reads the profile.** After the upload, the site parses the file and may overwrite fields that were already filled. Upload the resume first, then check every field against the career bank and correct the ones the parser got wrong.
4. **The date picker ignores typed text.** Pick the date by clicking the year, the month and the day in the picker. After picking, read the field to confirm the date it shows.
5. Leave sensitive fields for the user. Skip or ask when an answer is not known.
6. **The form saves to the profile.** The resume uploaded here becomes the selected resume on the user's MauKerja profile, and the name, nationality and other details entered are kept there for later applications. Tell the user before sending.
7. The banner that counts missing fields, "(Maklumat N kosong)", must be gone before the form can be sent. Use it as the check that nothing required is left.
8. Stop before the submit control, "Hantar Permohonan". List every field and the value entered.
9. After sending, the thank-you page offers email alerts for similar jobs. Leave the switch off.

## Company site

Claude works through the whole application, across every page.

1. Confirm the right job is open on the employer's own careers site. If an account is needed, the user creates it and signs in themself.
2. Go through each page: personal details, work history, education, screening questions, document upload.
3. Where the site parses the uploaded resume into fields, compare every parsed field with the resume and correct the ones it got wrong.
4. Leave consent boxes that are not about recruitment data, and legal declarations, for the user to read and tick.
5. Stop at the review page, before the final submit control.
6. Summarise every page: what was entered, what was left for the user, and anything that looked unusual.

Notes for common cases:

- **SmartRecruiters forms use shadow DOM.** The fields sit inside shadow roots, so a normal search of the page does not find them and a value set from outside may not stick. Click into each field and type, working from a screenshot, then read the field back to confirm the value was kept.
  - **City.** Clicking a suggestion may not register, and the form then rejects the page with "Please provide your place of residence". Type the city, press the down arrow, then Enter, and read the field back.
  - **Resume.** The file input is inside a shadow root as well. When the upload tool cannot reach it, attach the file to a temporary file input added to the page, copy the file from it to the form's own resume input, and remove the temporary input. Check that the file name shows under "Resume" before going on.
  - **Cover letter.** There is no upload for it. Paste the cover letter text into "Message to the Hiring Team".
  - **Second page.** "Next" leads to the screening questions, an optional marketing consent to leave unticked, and the required privacy notice box above the submit control.
- **Resume readers fill fields badly.** A site that reads the uploaded resume may put a nickname in brackets into the last name, split one job into several, or fill a skills box with every term in the file. Correct the name and the dates, and cut a flooded skills box down to the skills that matter for this job. Nothing that is not in the career bank is added while doing so.
- **Sites that reject long file names.** When an upload fails or the file does not appear, upload a copy with a short name, such as `Resume.pdf` or `<Name>-Resume.pdf`, with no spaces. Save that copy in the job's own subfolder under `job-applications/`, and keep the original under its full name in `generated-resume/`.
- **Sites that reject a plus sign in the phone number.** When the field shows an error on `+60…`, enter the number without the plus, or pick the country code from the list and enter the rest. Read the field back to confirm.
- **Sites that raise a browser alert after upload.** An alert blocks the page until it is dismissed, and the alert may be good news, such as "your resume has been attached". Tell the user what the alert says and ask them to dismiss it, then check that the upload was kept before going on. In a scheduled run, skip the job.
- **Applying without an account.** Some career portals take the application without an account and offer "Create your account" on the thank-you page. Do not create one. Record the candidate or application number the page shows in the tracker `Notes`.

## Email applications

Claude drafts. The user approves the recipient and the text before anything is sent. This holds at every automation level, and an email application is never sent in a scheduled run.

1. Take the address from the job ad. Show it to the user with the job link, so they can check it is the employer's. If the ad and the careers page show no address, say so and stop. Never guess an address, and never build one from a name and the company's domain.
2. Draft the subject and the body, and name the files to attach: the tailored resume and the cover letter.
3. Show the recipient, the subject, the body and the attachments.
4. Send only after the user approves both the recipient and the text in chat, or leave it as a draft for the user to send.

## Any other job board

Use the MauKerja level of care: go through the whole form, check parsed fields, stop before submit. Everything in "Rules for every channel" applies.
