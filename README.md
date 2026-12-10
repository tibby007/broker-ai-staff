# Broker AI Staff

A Business Loan Officer agent and the eight AI teammates it runs, built for commercial funding brokers. From Cheryl Tibbs' **Build Your Loan Officer Agent** class (Dec 9, 2026).

Every agent drafts. You approve before anything is sent, posted or submitted.

```
                    YOU (approve everything)
                              |
                 Business Loan Officer (manager)
                              |
        +---------------------+---------------------+
   FRONT DESK             DEAL DESK              GROWTH TEAM
   Executive Asst.        Qualifying Agent       Prospecting Agent
                          Lender Matcher         Follow-up Agent
                          Doc Chaser             Social Media Agent
                          Deal Packager
```

## What you need

- **Claude Pro** ($20/mo) and the **Claude Desktop** app ([claude.ai/download](https://claude.ai/download)). Plugins work on every plan; Cowork and scheduled tasks need a paid plan.
- A **Google account** (free) for Gmail, Calendar and Drive.
- Optional: Canva, Apollo, Calendly (free tiers).

No GitHub account needed.

## Install (about 10 minutes)

**Easiest, no git needed:** download [broker-staff.zip](https://github.com/tibby007/broker-ai-staff/raw/main/downloads/broker-staff.zip), then in Claude open **Customize**, then **Plugins**, click **Add**, choose **Upload plugin** and pick the file. Then skip to step 5 below.

**Or add the marketplace:**


1. Open Claude Desktop and click the **Cowork** tab.
2. Open **Customize** in the left sidebar, then the **Plugins** tab.
3. Click **Add**, choose **Add marketplace**, then **Add from a repository**, and enter: `tibby007/broker-ai-staff`
4. Find **broker-staff** and install it.
5. In the left sidebar, open **Projects**, click **+**, and choose **Start from scratch** (or **Use an existing folder**). Name it **My AI Staff** and paste these project instructions:
   > This is my AI staff for my funding brokerage. Every agent reads the my-brokerage folder in this project first: profile, lender grid, pipeline, compliance rules and wins-and-fixes. Start with the Loan Officer for any new lead. Every agent drafts; I approve before anything is sent, posted or submitted.
6. Open the **My AI Staff** project and start a task inside it. From now on, start every session from this project: the folder, instructions and memory are already there.
7. Type **set me up**. The Brokerage Setup agent asks about 13 short questions and creates your `my-brokerage/` folder: profile, lender grid, pipeline and compliance rules. At the end, say yes when the Executive Assistant offers to set up your 5 shifts.
8. In **Customize**, open **Connectors** and connect Gmail, Google Calendar and Google Drive (and your CRM, if you have one).
9. Paste a lead and say **"Loan Officer, take this one."**

Using Claude Code instead? Run `/plugin install broker-staff --marketplace tibby007/broker-ai-staff`.

Prefer to start small? `extras/claude-project-version/` sets up just the Loan Officer as a Claude Project by pasting one block of text.

## Connect your CRM (optional)

Connect your CRM in Claude (Customize, then Connectors). HubSpot is in the list; GoHighLevel can be added as a custom connector. Then the 7 AM brief lists new leads since yesterday, and the Loan Officer and Deal Desk log each deal's stage back with a short note. No CRM? Use a Google Sheet as your pipeline (a Zapier or n8n step can drop new leads into it) and name it in your profile. Agents only write stages and notes to your own CRM or Sheet, and they always tell you what they wrote.

## The staff

| Agent | What it does |
| --- | --- |
| **Business Loan Officer** | Takes the first conversation, builds the fact sheet, explains options in plain English, routes the deal |
| **Executive Assistant** | 7 AM brief, inbox triage, calendar, meeting prep, and the Friday team review: scoreboard, what's stuck, next week's top 3, keeps every agent in sync |
| **Qualifying Agent** | Go, Go with conditions or Not yet, plus red flags and fixes |
| **Lender Matcher** | Top 3 lenders from YOUR grid, and who to avoid |
| **Doc Chaser** | Doc checklist and day 1, 3, 5, 7 reminders |
| **Deal Packager** | One-page deal summary and the lender cover email |
| **Prospecting Agent** | Target lists with a reason to call each, first-touch drafts |
| **Follow-up Agent** | Who to touch this week, stale leads, renewal timing |
| **Social Media Agent** | A week of educational posts with image ideas |
| Brokerage Setup | The "set me up" interview that teaches the staff your shop |

Want a different name for an agent? Put it in your profile. The job titles are the defaults.

## Your files

Everything lives in `my-brokerage/` in the folder you connect. Templates are in `START-HERE/`. A fictional practice deal (Smith Trucking) and a demo lender grid are in `extras/sample-deal/`.

## The rules every agent follows

No promises on rates, payments, approval or timing. Agents draft, you send. Business facts only (ECOA and Reg B). CAN-SPAM on email. No texts without consent and no cold texting (TCPA). State disclosure and registration reminders. No SSNs, bank logins or account numbers in chat or email. No "guaranteed approval," "no credit check," "everyone qualifies" or "lowest rates." The full list is `START-HERE/compliance-rules.md`.

This is not legal advice. Check anything legal with your own counsel. Broker AI Staff is an independent resource by Cheryl Tibbs, not an official Anthropic or Claude product.
