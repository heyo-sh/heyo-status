# Deployment examples

Each directory is an SSR reference project for one supported framework on
Cloudflare Workers with D1. Install dependencies from the selected directory,
provide the D1 binding, then apply migrations before the first deployment. Use
Node.js 20.19+ for React Router TCP/TLS checks, or Node.js 22.12+ for Astro 7.

| Framework    | Cloudflare D1 + Workers                                |
| ------------ | ------------------------------------------------------ |
| React Router | [`react-router-cloudflare`](./react-router-cloudflare) |
| Astro        | [`astro-cloudflare`](./astro-cloudflare)               |

## Running them locally

`bun run example` boots either example against its local D1 database and
asserts the same contract against each, so a change can be checked everywhere
before it is released:

```bash
bun run example list                           # every example, its database and its port
bun run example up astro-cloudflare            # boot one with its database ready, seeded
bun run example smoke                          # walk both and assert the API contract
bun run example smoke react-router-cloudflare  # or just one
bun run example reset                          # drop the local D1 state
bun run example stop                           # kill anything left on ports 4313 and 4315
```

Nothing is left running when a command ends. Dev servers are stopped with their
whole process group, the ports are then verified to be free (a framework worker
that re-parents itself is killed by port), and a command refuses to start an
example whose port is still busy rather than testing a stale server.

Each example gets a fixed port (4313 and 4315) and its own local D1 state, so
nothing collides and no run reads another's rows. The harness applies the
bundled migrations with `wrangler d1 migrations apply heyo-status --local`.
React Router reaches that state through its framework dev proxy.
Astro/Cloudflare runs `astro dev` on macOS and uses a built Worker fallback on
Linux, where the Astro/Cloudflare dev runner crashes with a split Vite 7/8
tree. Generated starters use the framework dev server, so changing `theme`
refreshes the page.

The configs read the management token from a Worker binding; the harness writes
a temporary `.dev.vars` file for each local Worker. The library never reads the
variable implicitly. The smoke run exercises the write half of the API —
running checks, opening and resolving an incident, then reading it back out of
the snapshot, incident list and feed — through each adapter. `up` runs one
check before printing the URLs so the page is never empty. Dev-server output
lands in `.heyo-playground/<name>.log`. CI also builds both projects and boots
their actual Workers in `wrangler dev`; the framework dev proxies alone cannot
catch Worker-only startup errors.

The examples declare all three scheduler expressions and point
`migrations_dir` at the package migrations. Run
`wrangler d1 migrations apply heyo-status --remote` before deployment.
`D1StatusDatabase` and `PostgresStatusDatabase` expose `await database.migrate()`
for one-off deployment migration jobs; production request handlers do not run
migrations automatically.
