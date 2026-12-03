# Hi, I'm Heberty

Full-stack developer from Brazil. I build web APIs in Python (FastAPI) and Node.js,
and the Next.js + TypeScript interfaces that run on top of them.

Lately most of my work is the part users never see: who can read or change what,
sessions and login flows, caching, and the tests that keep those rules from breaking.

## Currently building

**[CardFeed](https://github.com/HebertyRichards/cardfeed)**: a spaced-repetition language app
that looks like a social network. Flashcards show up as posts in a feed, reviews run as
stories, and a level exam (CEFR A1 to C2) moves the learner up.

- FastAPI + PostgreSQL + Redis API, and a Next.js frontend with tRPC and TanStack Query.
- An AI tutor on each card, with voice replies, capped per plan and per day.
- Learners can publish their own decks; an AI check and moderation run before they go public.

## Recently shipped

**[Auditore Family](https://www.auditorefamily.com.br)**: a community forum where admins
decide, per role, who can read, post and comment in each area.

- FastAPI API (async SQLAlchemy, PostgreSQL, Redis) with a Next.js + TypeScript frontend
  that calls it from the server, never from the browser.
- Access rules are applied inside the SQL queries, so a listing never shows a topic the
  member can't open.
- DNS managed on Cloudflare.

## Stack

[![Stack](https://skillicons.dev/icons?i=html,css,js,ts,jquery,react,nextjs,tailwind,py,fastapi,nodejs,express,php,java,regex,postgres,mysql,redis,supabase,docker,githubactions,vitest,sentry,cloudflare,vercel,git,linux)](https://skillicons.dev)

| Area | Tools |
|---|---|
| Backend | Python, FastAPI, Pydantic, SQLAlchemy (async), Alembic, Node.js, Express, PHP, Java, Regex |
| Frontend | HTML, CSS, JavaScript, TypeScript, jQuery, React, Next.js, TanStack Query, Tailwind CSS, shadcn/ui, React Hook Form, Zod |
| Data | PostgreSQL, MySQL / MariaDB, Redis, Supabase |
| Testing & delivery | pytest, Vitest, Playwright, Storybook, Docker, GitHub Actions, Sentry, Cloudflare, Vercel |

## How I work

- **Rules first.** Business rules get written down before the code, and decisions that
  are hard to undo get a short record (ADR) with the trade-offs.
- **The server decides.** Permissions are checked in the API and inside the SQL query,
  never just hidden in the UI.
- **Fail closed.** If something a security check depends on goes down, the sensitive
  flow stops instead of running unprotected.
- **Tests tied to rules.** Each test is named after the rule it protects, and CI runs
  lint, type checks and integration tests before anything ships.

## Working together

Based in Brazil (UTC−3) and comfortable working with teams in other time zones.

- Email: [heberty.szlima@gmail.com](mailto:heberty.szlima@gmail.com)
- LinkedIn: [linkedin.com/in/heberty-lima](https://www.linkedin.com/in/heberty-lima)
