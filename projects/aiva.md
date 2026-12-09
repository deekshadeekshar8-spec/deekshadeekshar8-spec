# AIVA: AI Voice Sales Agent & Lead CRM

> Source code is private. This page describes the project.

AIVA places outbound sales calls with AI voice agents, analyses every finished call with Google Gemini, and updates the CRM automatically: lead status, score, next follow-up, and property details sent on WhatsApp. It was built for a real-estate sales team and removes the manual work of dialing, logging outcomes and scheduling follow-ups.

## What it does

- **Autonomous follow-up dialer.** When enabled, it checks every few minutes for leads whose follow-up is due and starts a call through a voice-AI platform.
- **AI call analysis.** Each transcript is classified by Gemini into an interest level (Hot Lead, Interested, Call Later, Not Interested, Wrong Number), with a summary and buying signals.
- **One source of truth for call outcomes.** A pure, fully tested function decides what happens to a lead after a call: no-answer retries every 4 hours, daily follow-ups for engaged leads, and leads that said "not interested" are never called again.
- **Lead scoring (0-100)** from real signals such as asking about EMI, requesting a site visit or confirming a budget.
- **Sales assistant features:** escalation, daily briefing, lost-lead analysis, follow-up and site-visit scheduling, reports.
- **WhatsApp property sharing** after each call (brochure, location, links), plus inbound WhatsApp handling.
- **Call-window enforcement:** calls only go out during allowed hours.
- **React dashboard** with a live call feed, lead list, reports and six named voice agents.

## Architecture

```
React + Vite dashboard  ->  Express API  ->  Voice-AI platform (calls)
                                 |                  |
                                 |<-- call poller --+
                                 v
                        Gemini (call analysis)
                                 |
                      call-outcome rules (pure)
                                 |
                Firestore (production) / local store (dev)
                                 |
                         WhatsApp Cloud API
```

The same server code is packaged for Firebase Cloud Functions, and a sync script plus a check keep the two copies identical.

## Tech stack

Node.js, Express, React 19, TypeScript, Vite, Tailwind CSS, Firebase (Firestore, Cloud Functions), Google Gemini, WhatsApp Cloud API, Vitest.

## Quality

- 20+ test files cover call-outcome rules, lead scoring, call windows, escalation, lead assignment, WhatsApp messages, reports and visits.
- A pre-deploy step syncs the functions, runs the tests and builds before every deploy.
- Real calls were reviewed by hand against transcripts. This found a voice agent pitching the wrong project, a lead wrongly closed after a positive answer, and very short calls closing leads. The prompt and rules were fixed.
