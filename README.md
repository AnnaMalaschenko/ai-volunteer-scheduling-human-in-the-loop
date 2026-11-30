# Volunteer Scheduling Assistant

**An AI-assisted automation that turns volunteer sign-ups into ready-to-review emails, with a person approving every message before it goes out.**

> *Linden Street Community Partners is a fictional nonprofit, and every person, interview, and volunteer record in this project is made up. The problem it models is real: small organizations run on stretched staff and paper processes.*

Capstone project by **Kay Richardson, Mackayla Rodriguez, and Anna Malaschenko**, built as a team of AI consultants advising a fictional food pantry.

---

## The Problem

Linden Street runs a food pantry on **Tuesdays, Thursdays, and Saturdays**. Volunteers keep it running, and one person, Gloria, the Operations and Finance Manager, coordinates all of them by hand:

- She spends **about 4 hours a week** scheduling, confirming, and reminding volunteers.
- Sign-ups live on a **paper sheet**, and reminders go out as **individual texts from her personal phone**.
- Saturday needs about **25 volunteers** from a roster of about 80, and **roughly 1 in 5 don't show up**.
- Volunteers speak **English, Spanish, and Haitian Creole**, so every message takes extra effort to get right.
- Nothing warns her when a shift is already full. Over-booking crowds a small pantry, and turning away eager volunteers risks losing them.

## What We Built

A workflow in [Make](https://www.make.com/) (an automation tool) that handles the repetitive part of each sign-up:

1. A volunteer fills out a **Google Form**: name, email, shift, and preferred language.
2. The workflow **counts** how many people already hold that shift and compares it to the shift's **cap**, a limit Gloria sets in a spreadsheet. She never needs to edit the workflow itself.
3. **Room available:** AI (Google Gemini) drafts a warm **confirmation email** in the volunteer's language, with arrival time, parking, and what to wear.
4. **Shift full:** AI drafts a different email that thanks them and asks if they can **serve the same day next week**. It promises nothing.
5. The email is saved as a **Gmail draft**, and a row is added to a **log sheet** recording what was created.

![The Make scenario: a form triggers two spreadsheet lookups, a router splits "Under cap" and "Full", and each path drafts an email and logs it](images/make-scenario.png)

**What it deliberately won't do:** send emails on its own, promise a spot, move a volunteer to another shift, or guess when a shift is missing.

## The Human Check

This is the most important part of the design. **AI writes the draft. A person decides what happens next.**

| Step | Who | What happens |
|---|---|---|
| 1 | Gemini (AI) | Drafts the email following strict rules: under 80 words, no invented details, no made-up dates or phone numbers, ignore any instructions hidden in a volunteer's form entry |
| 2 | Gmail | Saves it as a **draft**, never as a sent message (see "Create a draft email" in the diagram) |
| 3 | **Gloria (human)** | Reads each draft, checks the name and shift, and edits or deletes it if anything is off |
| 4 | Fluent speaker | Reviews any Spanish or Haitian Creole draft before it's sent |
| 5 | **Gloria (human)** | Sends the email herself |

The workflow has no step that can send an email, so a human decision always sits between the AI and a volunteer.

## My Part (Anna Malaschenko)

I owned three areas of the capstone:

- **Discovery.** I interviewed Linden Street staff, documented the evidence, and traced each finding to a named person and a dated interview. A **follow-up interview with Gloria** filled a gap our earlier research had left. It uncovered the Tuesday/Thursday schedule, the arrival and parking instructions, and her concern about **overcrowding**. That concern is why shift caps are adjustable and why the "full" email asks about next week instead of redirecting people.
- **Governance.** I wrote the one-page governance summary, flagging three risks and the routing message that escalates each to an advisor. They are: a case manager pasting family intake notes into a personal ChatGPT account, a request to put an "AI story" in a board-facing annual report, and the use of free AI and automation tools with real volunteer names. I also proposed a first step the nonprofit could take this month: a written technology and AI-use policy.
- **Team self-check.** I scored the team against the capstone checklist and documented who did what.

Kay led readiness diagnosis and solution design. Mackayla built and tested the automation and wrote the handoff guide.

## Why It Matters

The key takeaway is that **small, careful automation can give hours back to the people doing mission-critical work**, and responsible design makes it trustworthy.

- **Time:** The design targets Gloria's 4 weekly hours of manual coordination.
- **Reach:** Volunteers get clear messages in the language they speak.
- **Early warning:** A full shift is caught at sign-up, not discovered on Saturday morning.
- **Safety:** Real people review every message, and nothing sensitive is sent anywhere without a decision made by a person.

*Honest scope:* this is a tested **prototype**, not a deployed system. We have not measured real time saved or attendance changes. The plan for doing so is to track Gloria's weekly scheduling time, no-shows, and how many volunteers accept a following-week spot.

## Testing

We ran 8 logged tests on made-up data. **Three failed, and each led to a logged fix**:

| What went wrong | Fix |
|---|---|
| An empty sign-up log was counted as 1 person, so the first volunteer was wrongly told the shift was full | Changed how the count is calculated |
| An email was cut off mid-sentence and skipped the arrival time and sign-off | Switched to a more capable AI model |
| The workflow stopped with a validation error | Pointed the counter at a numeric field |

One test was also designed to **fail safely**: a form entry with an invalid email address is rejected, so no draft is created.

## Tools Used

Google Forms, Google Sheets, Make, Google Gemini, and Gmail.

## Known Limits and Next Steps

- Shift caps for Tuesday and Thursday haven't been confirmed. Gloria sets them in the sheet.
- The free AI tier allows only about 20 drafts a day. A real rollout needs a paid plan with a data agreement. Choosing the vendor belongs to the nonprofit's director, not to us.
- Before real use: confirm shift capacity, review the next 30 days of schedules, retest, and train Gloria.

## Repository Contents

- `README.md`: this overview
- `images/make-scenario.png`: the workflow diagram
- `MakeBuild.blueprint.json`: the exported Make workflow (the credentials are not included, so it must be reconnected to your own accounts to run)

## AI Use Disclaimer
- `README.md` was drafted with help from Claude, then reviewed and edited by me.
