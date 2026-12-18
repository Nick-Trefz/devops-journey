# AGENTS.md

Guardrails for AI assistants working in this repo. Keep this file short.

This is a public learning journal for a front-end engineer moving into DevOps.
The owner is experienced but new to DevOps, so explain *why*, not just *what*,
in a friendly, beginner-aware tone.

## Never

- **Never commit anything private. This repo is public.** That means no secrets,
  tokens, passwords, keys, `.env` files or Terraform state. It also means no
  street address, no real LAN IPs or other network details, and no personal or
  employer details. Use placeholders: `192.0.2.x` and `example.com`.
- **Never push to `main`.** Open a PR from a branch for review.
- **Never link to, quote or summarize private repos or private context.** The
  homelab repo is private for now; mention it generically ("my homelab repo").

If you aren't sure whether something is safe to publish, leave it out and ask.

## What this repo is

The record of the learning, not the systems themselves. Project repos hold the
code and configs; this repo holds how I got there.

| Folder / file | Purpose |
|---|---|
| `README.md` | What the repo is, projects table, ground rules |
| `ROADMAP.md` | Learning path as skills and certification milestones |
| `journal/` | One short entry per work session |
| `notes/` | Longer study notes (cert prep, concepts, cheat sheets) |

## Adding things

- **Journal entry:** create `journal/YYYY-MM-DD-short-title.md` using the
  template in `journal/README.md` (What I did / What I learned / What tripped me
  up / Next time). Short is fine; three bullets is a valid entry. Link to
  commits or PRs in project repos by URL only when they are public-safe.
- **Study note:** create `notes/topic.md`, one topic per file.
- **New project:** add a row to the projects table in `README.md`.
- Keep the roadmap's order; change dates or phases only when asked.
