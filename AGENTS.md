# AGENTS.md

Guidance for AI coding agents and contributors working in this repository.

## Project

React single-page application (Create React App 5, TypeScript and JavaScript) for Red5 TrueTime
WatchParty and Studio for Webinars. One code base builds both modes; the mode and endpoints come
from `.env*` files (see `.env.example` and `README.md`).

- `src/` application code; `public/` static files; `scripts/` build helpers (version and mode
  injection, extra files for the release zip).
- `configuration.json` tells deployments to download the zips from the latest GitHub release, so
  `.github/workflows/release.yaml` (runs on `v*` tags) must keep producing
  `truetime-watchparty.zip` and `truetime-webinar.zip`.

## Commands

```bash
npm ci
npx tsc --noEmit -p .                 # typecheck
npm run build:webapp:watchparty       # build/truetime-watchparty.zip (rewrites .env.example, scripts/extras)
npm run build:webapp:webinar          # build/truetime-webinar.zip (rewrites .env.example, scripts/extras)
npm run lint:check                    # ESLint
npm run pretty:check                  # Prettier
```

The build scripts rewrite `.env.example` and `scripts/extras/META-INF/context.xml` for the
chosen mode: run `git checkout -- .env.example scripts/extras`
afterwards and never commit those changes.

## Commits and pull requests

- Commit subjects: ticket key first when there is one (`WTW-123: Fix cohost mute`), then an
  imperative, capitalized summary, no trailing period, about 72 characters. One focused change per
  commit; never stage `build/`, `node_modules/` or `.env*` files other than `.env.example`.
- Open PRs into the current epic branch (`epic/watchparty-studio`, the default branch) and fill in
  the sections of `.github/pull_request_template.md`. One approval and green checks are required;
  merge with a merge commit. See [CONTRIBUTING.md](CONTRIBUTING.md) for the CI jobs.

## Security

- Never commit secrets: PubNub keys, reCAPTCHA secret, Stream Manager tokens, filled `.env*`
  files, certificates or private keys. This is a public repository.
- `sast-gitleaks` scans every PR; a finding blocks the merge. If a secret was committed, tell the
  team so it is rotated; removing it in a later commit does not remove it from history.
- `sast-trivy` scans `package-lock.json` (dev dependencies included), misconfigurations and
  secrets. Fix findings with `npm audit fix` where possible; every entry in `.trivyignore.yaml`
  needs a `statement` explaining why it is accepted.
