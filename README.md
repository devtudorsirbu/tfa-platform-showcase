# Training for Acro (TFA) Platform

TFA is the platform I designed for my own business, Training for Acro, which provides online training to help acrobats get better at acro. I plan and track my clients' training in a dashboard, and they follow it from an app on their phone.

**Live demo:** https://app.trainingforacro.club/demo (made-up data, reset nightly)

**Status:** In development. Subscription billing is built but not yet switched on.

![Client app: Home, Training and Progress screens](screenshots/client-app.png)

## Key features

**Coach dashboard**
- Exercise library with demo videos and coaching cues
- Workout and multi-week programme builders, assigned on a calendar
- Check-ins, habits, body metrics and progress for each client
- A small CRM: lead pipeline, tasks and automations

![Coach dashboard: a client's profile with today's session and calendar](screenshots/coach-dashboard.png)

**Client app (PWA)**
- Installs to the home screen; built mainly for iPhone
- A workout player with timers and set logging that works offline
- Check-ins, progress photos, training history and chat

**Public skills assessment**
- An acro skills questionnaire anyone can take; results show as a radar chart and can be saved, reaching the coach as a lead

<img src="screenshots/assessment-results.png" alt="Skills assessment results as a radar chart" width="300">

**Video**
- The coach uploads exercise videos; clients stream them in workouts and collections

**Push notifications**
- Alerts for messages, training and check-ins, with per-type settings and quiet hours

**Optional wearable data integration**
- Clients can share daily sleep, recovery and activity summaries with their coach

**AI assistant tools (MCP)**
- 106 tools let the coach manage leads, clients and training through an AI assistant in plain language
- Destructive actions need explicit confirmation, and every call is logged

## Architecture

One Next.js app on Vercel serves every screen. Supabase holds all permanent data, sign-in and files, with access rules that limit each client to their own records. Convex handles only live state: chat delivery, typing indicators and live sessions. Cloudflare Stream plays video, and notifications use standard web push. The MCP server runs on the coach's computer, for their AI assistant.

```
Coach / Client / Visitor
          |
  Next.js app (Vercel)
   |       |         |          |
Supabase  Convex  Cloudflare  Web push
(data)    (live)  (video)     (alerts)
   |
MCP server <- coach's AI assistant
```

## Privacy and compliance

These are design decisions, not a legal certification.

- **Designed with GDPR in mind:** a privacy policy for EU and UK users, and the main database hosted in the EU.
- **Health data as special-category data:** processed on the client's explicit consent. A client withdraws consent by deleting the data, and deleted readings are erased for good after 30 days.
- **Erasure on request:** a client asks from Settings to have their account and data erased, and the coach runs the erase.
- **Least access:** clients read only their own records; the coach account uses two-factor authentication.
- **Optional wearable data integration:** connected by the client through the provider's own consent screen; daily summaries only, deleted on disconnect.
- **Kept away from AI:** the AI assistant tools cannot read wearable data, body metrics or food logs, and an automated test checks this.
- **Minimal collection:** assessment answers stay in the visitor's browser until saved. No advertising or tracking cookies.

## My role

- Wrote the product spec and designed the UX
- Chose the architecture and stack
- Set the privacy and legal requirements
- Reviewed and tested the AI coding agents' work

Source code is private. Try the [demo](https://app.trainingforacro.club/demo), and get in touch on [LinkedIn](https://www.linkedin.com/in/tudorsirbu/) or through [my website](https://dev.tudorsirbu.com/) if you'd like to see more.
