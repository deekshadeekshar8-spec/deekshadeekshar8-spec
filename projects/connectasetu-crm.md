# ConnectASetu CRM

> Source code is private. This page describes the project.

A lead-management and call-tracking CRM for a real-estate sales team. Leads come in from ads and phone systems, are routed to the right employee automatically, and every call, follow-up, site visit and outcome is tracked in one place, on the web and in an Android app.

## Features

- **Lead capture:** Facebook Lead Ads (webhook plus a backup poller), Excel/CSV import, and inbound calls from cloud telephony providers.
- **Automatic lead routing:** round-robin and rule-based assignment per team, with guards against duplicate or lost leads.
- **Lead pipeline:** lead tracker, client pipeline, follow-up queue, site-visit booking with OTP confirmation, and a timeline for each contact.
- **Call tracking:** click-to-call, call logs and recordings, caller identification against the contacts database, Android call-log sync and a floating in-call dialer.
- **Teams and permissions:** role-based access for admins, team admins and employees, several companies and teams, admin "log in as", forced logout and device sessions.
- **Reports:** daily and hourly reports, call-performance charts and an audit log.
- **Notifications:** push notifications and WhatsApp messaging.
- **AI assist:** Gemini summaries and lead scoring.

## Tech stack

React 19, TypeScript, Vite, Tailwind CSS, Recharts, Firebase (Auth, Firestore, Storage, Cloud Functions), Capacitor (Android/iOS) with custom native Java plugins, Google Gemini.

## Structure

| Part | What it contains |
|---|---|
| Web app | 30+ screens: dashboards, leads, pipeline, calls, tasks, reports, settings |
| Services | Auth, lead engine, scheduler, call tracker, integrations |
| Cloud Functions | Webhooks, lead routing, scheduled reports, notifications, sessions |
| Mobile | Capacitor Android app with call-state, call-recording and dialer plugins |
