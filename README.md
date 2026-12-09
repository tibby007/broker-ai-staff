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

1. Open Claude Desktop and click the **Cowork** tab.
2. Open **Customize** in the left sidebar, then the **Plugins** tab.
3. Click **Add**, choose **Add marketplace**, then **Add from a repository**, and enter: `tibby007/broker-ai-staff`
4. Find **broker-staff** and install it.
5. Connect a folder on your computer to Cowork (for example one named `My AI Staff`).
6. Type **set me up**. The Brokerage Setup agent asks about 12 short questions and creates your `my-brokerage/` folder: profile, lender grid, pipeline and compliance rules.
7. In **Customize**, open **Connectors** and connect Gmail, Google Calendar and Google Drive.
8. Paste a lead and say **"Loan Officer, take this one."**
9. Set the five scheduled shifts in `scheduled-tasks/README.md`.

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
