# Supervised Job Apply Framework

Tailored for every job. You stay in control.

An Agent Skill (SKILL.md format) by Lejiend that takes one job ad from capture to a logged application. Claude prepares, you review, you submit. Built with the Claude in Chrome extension.

| Skill | Description |
| --- | --- |
| job-apply-framework | Fit score and gaps against your career bank, a tailored ATS-safe resume and cover letter, your review, assisted applying on LinkedIn, MauKerja or a company site, your own submit, a Google Sheet log and a notification. |

## The framework

```mermaid
flowchart TD
    CB[/"Career bank<br/>All your experience"/] --> S2
    PM[/"Profile mode<br/>Fresh grad or pro"/] --> S3

    S1["01 Capture JD<br/>Paste link or text"] --> S2["02 Match<br/>Fit score + gaps"]
    S2 --> S3["03 Tailor<br/>Resume + cover letter"]
    S3 --> S4(["04 You review<br/>Approve or edit"])

    subgraph APPLY["05 Apply"]
        L["LinkedIn<br/>Claude prepares, you click"]
        M["MauKerja<br/>Claude fills, you check"]
        C["Company site<br/>Full assist"]
    end

    S4 --> L
    S4 --> M
    S4 --> C

    L --> S6
    M --> S6
    C --> S6

    S6(["06 You submit<br/>Nothing sent without you"]) --> S7["07 Google Sheet<br/>Every job logged"]
    S7 --> S8["08 Notify<br/>Telegram · Discord · WhatsApp"]
```

| Step | Name | Who | Outcome |
| --- | --- | --- | --- |
| Set up once | Career bank | You | All your experience in one file |
| Set up once | Profile mode | You | Fresh grad or pro |
| 01 | Capture JD | Claude | Paste a link or the text |
| 02 | Match | Claude | Fit score and gaps |
| 03 | Tailor | Claude | Resume and cover letter |
| 04 | You review | **You** | Approve or edit |
| 05 | Apply | Claude and you | LinkedIn, MauKerja or company site |
| 06 | You submit | **You** | Nothing sent without you |
| 07 | Google Sheet | Claude | Every job logged |
| 08 | Notify | Claude | Telegram, Discord or WhatsApp |

## Ground rules

- **No fake experience.** Every line comes from your career bank.
- **Human pace on job sites.** One job at a time. No bulk applying.
- **Nothing sent without you.** You press submit.

## Install in Claude

In Claude Code:

```
/plugin marketplace add lejiend/supervised-job-apply
/plugin install lejiend@supervised-job-apply
```

Then run it with a job link or a pasted job description:

```
/lejiend:job-apply-framework https://example.com/jobs/data-analyst
```

For the steps that touch a job site, install the Claude in Chrome extension and sign in to the job site yourself.

## What is in the skill

```
plugins/lejiend/skills/job-apply-framework/
├── SKILL.md                      The eight steps and the ground rules
├── references/
│   ├── resume-rules.md           Sections, order, bullets, ATS structure, keywords
│   └── channels.md               LinkedIn, MauKerja and company site
└── templates/
    ├── career-bank.md            Fill this in once
    └── tracker-columns.md        Google Sheet columns
```

## First run

1. Run the skill. It creates `career-bank.md` from the template and asks for your experience and your profile mode.
2. Paste a job link or the job description.
3. Read the fit score and gaps, then the tailored resume and cover letter.
4. Approve or edit.
5. Let Claude help with the form, then press submit yourself.
6. The job is logged in your Google Sheet and you get a notification.

## Licence

MIT
