# GitHub repository setup

The workflow definitions live in `.github/workflows/`. CI runs on pull
requests; `release.yml` runs only on pushes to `main` and calls the same CI
before it versions and publishes packages. `codeql.yml` scans both pull
requests and `main` weekly. `audit.yml` runs `bun audit` weekly and on
dependency changes; it reports advisories without blocking merges or
releases. Dependabot checks the Bun workspace and GitHub Actions weekly;
`dependabot-automerge.yml` merges its patch and minor updates once the
required checks pass.

## Branch protection

Protect `main` with a ruleset: require pull requests, disallow force pushes
and deletion, and require the `Quality`, `Deployment examples` and all three
`Node runtime` checks plus `Analyze JavaScript and TypeScript` (CodeQL) before
merging. Do not require branches to be up to date: Release verifies `main`
again before publishing, and the requirement would turn every merge into an
update-and-wait for the other open pull requests. Add the organization's
`heyo-release` GitHub App to the ruleset's bypass list; it commits the
versions to `main`. Allow auto-merge in the repository settings. Set an
approval requirement only when
another maintainer can review pull requests:
a solo maintainer cannot approve their own PR. Revisit the protection rules
when the team grows.

The deployment job exercises all six example projects and boots each of the
three production Workers, including SSR pages; an API-only health check is not
sufficient to catch React runtime problems. React Router uses Vite 7; Vite 8
currently emits a Rolldown runtime that cannot start inside a Cloudflare Worker.
The Astro/Cloudflare example builds the app before booting its local Worker,
instead of relying on the Cloudflare/Vite dev adapter (which fails to start on
some Linux runners when both Vite majors share a workspace).

## npm release environment

Create the `npm` environment and allow only `main` to deploy to it, without
required reviewers: merging a changeset into `main` is the release decision.
Do not put a publish token in repository-wide secrets. The first publish needs
an npm token with publish access to both `@heyo-sh/heyo-status` and
`@heyo-sh/create-heyo-status`, stored as the `NPM_TOKEN` **environment
secret**. The `HEYO_RELEASE_CLIENT_ID` variable and `HEYO_RELEASE_PRIVATE_KEY`
secret (both also as Dependabot secrets) let the workflows act as the
`heyo-release` app.

After the packages exist, configure npm Trusted Publishing for each package
(`heyo-sh/heyo-status`, `release.yml`, environment `npm`) and delete the
environment token. Do not publish from a local machine. Follow
[RELEASING.md](../RELEASING.md) for the release sequence.

## Security and community

Enable Issues, Discussions, Dependabot alerts/security updates and private
vulnerability reporting. Vulnerabilities belong in private advisories, not
public issues. Public issues and pull requests use the templates under
`.github/`; generated projects must not contain credentials or `.env` files.
