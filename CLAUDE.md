# Drape

Drape is a mobile-first web app for keeping a digital closet, building outfits, and planning what to wear. It is a personal tool with one user. The full spec is in `docs/PRD.md`; progress is tracked in `docs/PROGRESS.md`.

## Read first

- `docs/PRD.md`: requirements, data model, and the Build plan (milestones 0 to 15).
- `docs/PROGRESS.md`: which milestone is current and what has been decided so far.

## Rules

- Build only the milestone named in the prompt. Do not start work from a later milestone, even if it looks easy to add.
- Give a plan first (files to add or change, schema migrations, how it will be tested) and wait for approval before writing code.
- When a milestone is finished: run the tests, explain how to verify its "done when" condition on a phone, and update `docs/PROGRESS.md`.
- If the PRD is unclear or something in it turns out not to work, stop and ask. Record the decision in `docs/PROGRESS.md`.
- Never commit secrets. API keys and Supabase keys go in `.env.local`, which stays in `.gitignore`. Keep `.env.example` up to date with the variable names only.

## Stack

- Front end: Next.js (React, TypeScript), installable as a PWA, designed for phone widths first.
- Backend: Supabase for Postgres, sign-in (magic link and Google) and image storage.
- Access control: row-level security on every table; each user reads and writes only their own rows.
- AI calls (tagging, stylist) run in server functions and return structured JSON. Never call an AI API from the browser.

## Conventions

- Every table that holds user data has an `owner` column referencing the user, even though there is one user today.
- Database changes go in migration files committed to the repo. Do not change the schema by hand in the Supabase dashboard.
- Sign-in is limited to an allowlist of email addresses read from an environment variable.
- Keep both the original image and the cutout for every item.
- Test inputs live in `test-assets/` (closet photos and product links). Use them for every check so results are comparable.

## Commands

To be filled in during milestone 0, once the project is scaffolded:

- Install:
- Run locally:
- Test:
- Lint and type-check:
- Apply database migrations:
- Deploy:
