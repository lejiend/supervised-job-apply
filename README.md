# Supervised Job Apply Framework

Tailored for every job. You stay in control.

An Agent Skill (SKILL.md format) by Lejiend that takes one job ad from capture to a logged application. Claude prepares, you review, and nothing is sent without your approval. It runs in the Claude in Chrome extension, which is required.

| Skill | Description |
| --- | --- |
| job-apply-framework | A setup check and a one-time intake, then for each job: fit score and gaps against your career bank, a tailored ATS-safe resume, CV and cover letter for each job, your review, assisted applying on LinkedIn, MauKerja, a company site or by email, your approval before anything is sent, a Google Sheet log and an email notification. |

## The framework

```mermaid
flowchart TD
    CB[/"Career bank<br/>All your experience"/] --> S2
    PM[/"Profile mode<br/>Fresh grad or pro"/] --> S3

    S1["01 Capture JD<br/>Paste link or text"] --> S2["02 Match<br/>Fit score + gaps"]
    S2 --> S3["03 Tailor<br/>Resume, CV + cover letter"]
    S3 --> S4(["04 You review<br/>Approve or edit"])

    subgraph APPLY["05 Apply"]
        L["LinkedIn<br/>Easy Apply"]
        M["MauKerja<br/>Full form"]
        C["Company site<br/>Every page"]
    end

    S4 --> L
    S4 --> M
    S4 --> C

    L --> S6
    M --> S6
    C --> S6

    S6(["06 You submit<br/>Nothing sent without your approval"]) --> S7["07 Google Sheet<br/>Every job logged"]
    S7 --> S8["08 Notify<br/>Email to you"]
```

| Step | Name | Who | Outcome |
| --- | --- | --- | --- |
| Set up once | Career bank | You | All your experience and standing answers in one file |
| Set up once | Profile mode | You | Fresh grad or pro |
| 01 | Capture JD | Claude | Paste a link or the text |
| 02 | Match | Claude | Fit score and gaps |
| 03 | Tailor | Claude | Resume, CV and cover letter, for each job |
| 04 | You review | **You** | Approve or edit |
| 05 | Apply | Claude and you | LinkedIn, MauKerja, company site or email |
| 06 | You submit | **Your approval** | Nothing sent without your approval |
| 07 | Google Sheet | Claude | Every job logged |
| 08 | Notify | Claude | One email to you through Gmail. WhatsApp Web, Telegram or Slack if you prefer |

## Ground rules

- **No fake experience.** Every line comes from your career bank.
- **Human pace on job sites.** One job at a time. No bulk applying.
- **Nothing is sent without your approval.** Approval is either your go-ahead in chat for that specific application, after Claude lists every field, or the standing approval you recorded for a scheduled run. Claude says which one applies.

## Set up

Connect these three before the first run. The skill checks them every time it starts.

1. **Claude in Chrome connected.** Install the Claude in Chrome extension, sign in to it, and keep Chrome open. It is required: the skill stops if it is not connected. Sign in to LinkedIn and MauKerja yourself, in Chrome.
2. **Gmail connected.** Connect Gmail in your Claude connectors. Notifications are sent by email to your own address.
3. **Google Sheets connected.** Connect Google Sheets (and Google Drive) in your Claude connectors. Every job is logged in a sheet.

## Notify channels

| Channel | How it is sent |
| --- | --- |
| Gmail (default) | The Gmail connector (MCP) |
| WhatsApp | WhatsApp Web in Chrome, as a message to yourself. Never an unofficial WhatsApp API |
| Telegram | The official Telegram Bot API, with your own bot |
| Slack | The official Slack API |

## Install in Claude

In Claude Code:

```
/plugin marketplace add lejiend/supervised-job-apply
/plugin install lejiend@supervised-job-apply
```

## Run it

The shortest prompt:

```
/job-apply-framework start
```

The namespaced form does the same, and is the one to use if another plugin has a skill with the same name:

```
/lejiend:job-apply-framework start
```

| Argument | What it does |
| --- | --- |
| `start`, or nothing | Checks the setup, asks the one-time intake, then asks what to do next: apply to a job link, or auto search and apply for a role |
| A job link or pasted job text | Goes straight to step 01 for that job |
| `autosearch-and-apply <role>` | Auto search and apply. Type the role you are interested in, and Claude searches and applies in Chrome, one job at a time. Add a number to set how many: `autosearch-and-apply data analyst 10`. If you forget the role, it asks for it |
| `status` | Reads the tracker sheet and summarises applications, follow-ups due, and what to prepare next: the gaps that came up in the most jobs |

```
/job-apply-framework https://example.com/jobs/data-analyst
```

## Asked once

At `start`, the skill asks everything a job form is likely to ask, in small groups, and saves the answers in `career-bank.md` under "Standing answers". It does not ask again for anything saved there.

Once 90% of it is answered, with the must-haves in (experience, target roles, salary range, right to work, notice period, contact), and once you have applied successfully on each channel (LinkedIn, MauKerja and a company site), the skill asks whether to run on its own every day at 08:00. You approve the first few applications yourself. After your yes, the daily run is fully autonomous: it finds, tailors, applies and emails you, inside the skip conditions, and you can switch back at any time. The balance is covered by the nearest assumption, such as entering your salary floor when an ad states no salary. Every assumption is listed in the tracker and in the email, for you to confirm or correct. Facts about you are never assumed.

The last question is how much to automate, which decides what the 08:00 run may do:

| Level | What Claude does |
| --- | --- |
| (a) Prepare only | Prepares the documents and the answers. You fill the form |
| (b) Fill and stop | Fills the form and stops before submit. You press submit |
| (c) Submit after go-ahead | Submits after your go-ahead in chat for each job |
| (d) Scheduled run | The daily run submits on its own, inside the skip conditions you agreed to. There is no daily limit unless you set a number |

## What is in the skill

```
plugins/lejiend/skills/job-apply-framework/
├── SKILL.md                      Arguments, pre-flight, intake, the eight steps, daily run
├── references/
│   ├── resume-rules.md           Sections, order, bullets, ATS structure, keywords
│   └── channels.md               LinkedIn, MauKerja, company sites and email
└── templates/
    ├── career-bank.md            Your experience and standing answers
    └── tracker-columns.md        Google Sheet columns
```

## First run

1. Run `/job-apply-framework start`. It checks Claude in Chrome, your job site sign-ins, Google Sheets and Gmail.
2. Answer the one-time intake. To fill the career bank (your career info), give your existing LinkedIn profile, your diploma and degree certificates, any other certificates, and any PDF profile, resume or CV. No payslip? It just asks for your salary, and for the range you expect. It creates `career-bank.md` and copies your documents into the project if you allow it.
3. Paste a job link or the job description. Or run `/job-apply-framework autosearch-and-apply <role>`: type the role you are interested in and how many jobs to apply to.
4. Read the fit score and gaps, then the tailored resume and cover letter, with what changed, the keywords and the experience behind them, the remaining gaps and any assumption.
5. Approve or edit.
6. Claude fills the form and lists every field. You press submit, or give the go-ahead, depending on the level you chose.
7. The job is logged in your Google Sheet, with its gaps, so you can see what knowledge to prepare. You get one email for the run.

Each job gets its own resume, CV and cover letter, saved as PDF in `generated-resume/` and named `<YYYY-MM-DD> <Company> - <Role> - Resume.pdf`, `… - CV.pdf` and `… - Cover Letter.pdf`. The editable HTML is in `applications/<company>-<role>/`.

## Licence

MIT
