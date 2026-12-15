# Releasing Heyo Status

Packages are versioned with [Changesets](https://github.com/changesets/changesets)
and published only by GitHub Actions. Both packages are MIT licensed and ship a
copy of `LICENSE`.

| Package                       | Contents                           |
| ----------------------------- | ---------------------------------- |
| `@heyo-sh/heyo-status`        | runtime, adapters, CLI, UI, themes |
| `@heyo-sh/create-heyo-status` | project generator and templates    |

## One-time repository setup

Configure branch protection, security reporting and CI as described in
[docs/GITHUB-SETUP.md](docs/GITHUB-SETUP.md). Only the Release workflow on
`main` can publish; a pull request cannot.

1. In npm, verify that the account creating the token is a member of the
   `@heyo-sh` organization and can publish organization packages. Do not create
   either package in npm's UI: the first release creates
   `@heyo-sh/heyo-status` and `@heyo-sh/create-heyo-status` automatically.
2. For the first publish only, create an npm automation or granular token with
   publish access to those two packages (or to the `@heyo-sh` scope).
3. In GitHub, create an environment named `npm` and restrict it to `main`. Do
   not add required reviewers: merging a changeset into `main` is the release
   decision.
4. Add the token as the `NPM_TOKEN` secret in that `npm` environment, not as a
   repository-wide secret. The publish job reads it as `NODE_AUTH_TOKEN`.
5. In npm, enable 2FA for the owning account or organization and grant publish
   access only to the required maintainers.
6. Install the organization's `heyo-release` GitHub App on the repository and
   add it to the bypass list of the `main` ruleset. Set the
   `HEYO_RELEASE_CLIENT_ID` variable and the `HEYO_RELEASE_PRIVATE_KEY` secret,
   and both again as Dependabot secrets for `dependabot-automerge.yml`. The app
   commits the versions to `main`; `GITHUB_TOKEN` cannot bypass the ruleset,
   and the pushes and merges it makes do not start workflows.
7. Once the packages exist on npm, configure each package's **Trusted
   Publisher** for the `heyo-sh/heyo-status` repository, the `release.yml`
   workflow and the `npm` environment, then remove `NPM_TOKEN`. The workflow
   requests `id-token: write` and publishes over OIDC only.
   Create a configuration only when a release can follow within two days: npm
   expires a trusted publisher that has not completed a publish by then, while
   a validated one never expires. Under **Allowed actions**, also allow
   `npm publish`; with `npm stage publish` alone every release waits for an
   approval on npmjs.com.

## Before a release

1. Run `bun run quality`, `bun run example smoke`, and
   `bun run scaffold:smoke` locally (the latter installs packed tarballs and
   boots generated Cloudflare Workers). Use Node.js 20.19+ for native TCP/TLS
   checks with Next.js or React Router and 22.12+ for Astro 7. CI also verifies
   the compiled checkers on Node 20.19, 22.12 and 24, builds all six examples
   and boots all three production Workers including SSR pages. Check the weekly
   **Dependency audit** run before merging. Until `@vercel/routing-utils` updates its
   fixed `path-to-regexp@6.1.0` dependency, this repository and generated
   Vercel projects apply parent-scoped overrides to patched versions 6.3.0 and
   8.4.2. Keep Bun at 1.4.3+ (older versions ignore scoped overrides) and revisit
   the override when the upstream package is fixed. Also audit installed
   generated projects separately: the Vercel CLI has other upstream advisories
   not covered by this routing fix.
2. Inspect the published file lists with `bun pm pack --dry-run` in each package
   and confirm `dist`, `templates`, `README.md` and `LICENSE` are present, and
   that no `.env`, database file or source map of a private file is included.
3. Merge to `main` only after the `Quality`, `Deployment examples`, three
   `Node runtime` and CodeQL jobs pass: the merge publishes.

## Normal release flow

Merge = release: there is no version pull request and no approval step.

1. For every user-facing change, run `bun run changeset`, choose the smallest
   correct semver bump and commit the generated file with the change.
2. Merge the pull request into `main` (or turn on auto-merge when opening it).
3. The **Release** workflow verifies `main` with the full CI. The `heyo-release`
   app then runs `bun run version-packages`, commits the versions and
   changelogs straight to `main`, publishes them to npm and creates the tags
   and GitHub Releases.

A merge without changesets only runs the verification. When several pull
requests land in quick succession, the newest Release run versions all of their
changesets together and the older runs end with a notice. If publishing fails
after the version commit landed, fix the cause and start **Release** by hand on
`main` (Actions → Release → Run workflow): a manual run publishes every version
that is not on npm yet. Re-running the failed run does nothing, because `main`
has moved on.

`bun run version-packages` applies the pending Changesets.

Never publish from a local machine.
