---
"@heyo-sh/heyo-status": minor
"@heyo-sh/create-heyo-status": minor
---

Drop Next.js and Vercel support. Heyo Status now targets React Router and Astro, deployed to Cloudflare Workers with D1 or self-hosted with SQLite or PostgreSQL.

Breaking changes:

- `@heyo-sh/heyo-status/next` and `nextStatusHandler` are removed.
- `@heyo-sh/heyo-status/deployments/vercel`, `vercelCronHandler` and `runVercelCron` are removed. Import `postgres` from `@heyo-sh/heyo-status/db/postgres` instead.
- The `cronSecret` option is removed; a configuration that still sets it fails validation.
- `create-heyo-status` no longer offers `--template next` or `--deployment vercel`. PostgreSQL remains available with `--deployment later`.
