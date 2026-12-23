# Ustoz — teaching platform for tutors and learning centres

A web platform where a teacher opens a group, runs live lessons, sets homework and tracks attendance, and students do the work from a phone or computer.

> The source code is private. This repository documents what it does and how it is built. I am happy to walk through the code in an interview.

![Student home, test data](docs/student.png)

## Features

- Groups, homework, tests, attendance, ratings and payment tracking
- Live lessons with chat, screen sharing and a shared whiteboard with formulas
- Video lessons with streaming playback
- Notifications in the browser and in Telegram
- **Different numbers for every student.** The teacher writes a template and each student gets their own variant, which makes copying harder.

| Tests | Whiteboard on a phone |
|---|---|
| ![Tests](docs/tests.png) | <img src="docs/whiteboard-mobile.png" width="260" alt="Whiteboard"> |

## Stack

React 19, TypeScript, Vite, Tailwind CSS 4 · Fastify, Drizzle ORM, PostgreSQL · LiveKit (WebRTC) · Vitest, Playwright

## Engineering

- **Core and modules.** Authentication, permissions and audit live in a small core. Each feature is a separate module.
- **Security.** Argon2id passwords, hashed server-side sessions, CSRF protection, signed file links, and ownership checks on requests.
- **Tests.** More than 800 API and web tests, plus end-to-end browser tests.

**Status:** working on a local network. Not yet deployed for public use.

## Author

**Elnazar Sharopov** · [GitHub](https://github.com/elnazariy20) · [elnazariy.uz](https://elnazariy.uz) · [Telegram](https://t.me/al_elnazariy_20)
