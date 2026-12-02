# Job Application Tracker

A single-page job application tracker that runs entirely in the browser. Track applications through a Kanban pipeline, manage tasks and notes per role, extract skills from job descriptions, score your resume against them, and see funnel analytics.

**Live demo:** _add your GitHub Pages link here after deploying_

## Features

- Kanban board with 8 stages: SAVED, APPLIED, OA, SCREEN, TECH, HM, OFFER, REJECT
- Per-application detail panel: job description, tasks with due dates, notes, stage history
- Skill extraction from pasted job descriptions (keyword matching)
- Resume match score with missing skills highlighted
- ICS calendar reminders with a 30-minute alarm
- Analytics: stage funnel built from stage history, response rate, offer rate, applications per week
- CSV import and export
- Light and dark mode, data saved in the browser (localStorage)

## Run locally

No install needed. Download the repo and open `index.html` in any browser.

## Deploy with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## CSV format

```
company,roleTitle,url,stage,location,source
Acme,Backend Intern,,APPLIED,Remote,LinkedIn
```

## How the funnel works

Each stage change is logged in the application's history. The funnel counts every stage an application ever reached, so an application that got to SCREEN and was later rejected still counts at SCREEN. A plain count of current stages would hide this.

## Roadmap: full-stack version

The next step is a full-stack version with the same features plus accounts and server-side storage:

- Next.js + Tailwind frontend
- NestJS API with JWT auth and validation
- Prisma + PostgreSQL (with a `StageHistory` table)
- BullMQ + Redis for reminder jobs
- Optional FastAPI service for keyword extraction
- Docker Compose for local setup

## Limitations

- Data lives only in one browser; clearing site data erases it
- Skill extraction uses a fixed keyword list, not NLP
- CSV import does not handle quoted commas

## License

MIT
