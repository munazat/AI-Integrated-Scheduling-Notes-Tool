<img src="docs/card.svg" width="100%" alt="Meeting notes tool: turns calendar events and rough meeting notes into decisions, action items and follow-ups.">

# Meeting notes tool

Connect a Google Calendar, write rough notes against a meeting, and get back a structured summary: action items, decisions, key points and follow-ups. A demo mode with sample calendar data runs the whole flow with no accounts or API keys.

![Landing page](docs/screenshots/landing-page.png)

## How it works

```mermaid
flowchart LR
    G[Google Calendar<br/>OAuth2] --> E[Events]
    E --> N[Notes written<br/>against an event]
    N --> S[Summaries service<br/>NestJS]
    S -->|ANTHROPIC_API_KEY set| C[Claude API<br/>returns JSON]
    S -->|no key| M[Mock summary]
    C --> D[(MongoDB)]
    M --> D
    D --> W[Dashboard<br/>Next.js]
```

1. **Calendar.** Events are pulled from Google Calendar with OAuth2 and used as the context for each note.
2. **Notes.** Raw notes are saved against a specific event.
3. **Summary.** The note goes to the Claude API, which is asked for strict JSON: `actionItems`, `decisions`, `keyPoints` and `followUps` ([`summaries.service.ts`](apps/api/src/modules/summaries/summaries.service.ts)). Without a key it falls back to a labelled mock summary, so the page never breaks.

The dashboard has an inference trace panel that shows each step when you press Summarise.

<table>
<tr>
<td><img src="docs/screenshots/sign-in.png" alt="Sign-in page with Google sign-in and a demo button"></td>
<td><img src="docs/screenshots/dashboard-demo.png" alt="Dashboard with calendar, notes, summaries and the inference trace"></td>
</tr>
</table>

## Quick start

Try it without setup: start the app and press **Try with Demo Data** on the sign-in page.

```bash
git clone https://github.com/munazat/AI-Integrated-Scheduling-Notes-Tool.git
cd AI-Integrated-Scheduling-Notes-Tool
npm install
npm run dev          # API and web app together; open http://localhost:3000
```

For live data, copy `.env.example` to `apps/api/.env` and `apps/web/.env.local`, then set a MongoDB connection string (the Atlas free tier works, see [`DEPLOYMENT.md`](DEPLOYMENT.md)), Google OAuth client ID and secret, and optionally `ANTHROPIC_API_KEY`.

## Where it falls short

- **No automated tests or CI yet.** The first tests planned are around parsing Claude's JSON and the mock fallback.
- **Summaries are not evaluated.** Nothing measures whether the action items are right; a person should check them.
- **Redis is in `docker-compose.yml` but not used yet.**

## Built with

| Layer | Technology |
|---|---|
| Web | Next.js 14 (App Router), React, Tailwind CSS, TanStack Query |
| API | NestJS, Passport (Google OAuth2), JWT sessions |
| Data | MongoDB Atlas, Mongoose |
| AI | Anthropic Claude API |
| Shared | TypeScript types shared through an npm workspace package |

## Author and licence

Built by [Munaza Tariq](https://github.com/munazat). No licence has been chosen yet.
