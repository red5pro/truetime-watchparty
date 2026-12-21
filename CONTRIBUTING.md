# Contributing

## Branches and pull requests

- The current epic branch (`epic/watchparty-studio`) is the default and release branch. It is
  protected: changes land only through a pull request with one approval and passing checks.
- Branch from the epic branch, e.g. `feature/<TICKET>` or `bug/<TICKET>`.
- Merge with a merge commit. Do not force-push the epic branch.
- Label emergency fixes `hotfix`. They still need a review and passing checks.
- Releases: push a `v*` tag; `release.yaml` builds both modes and attaches the zips to a GitHub
  release.

## Checks

Every pull request to an `epic/**` branch or `main` runs these GitHub Actions jobs. All must pass.

| Job             | What it runs                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------ |
| `ci-build`      | `npm ci`, `tsc --noEmit` and both release builds (`build:webapp:watchparty`, `build:webapp:webinar`) on Node 18 |
| `ci-lint`       | `npm run lint:check` (ESLint) and `npm run pretty:check` (Prettier)                              |
| `ci-yaml`       | `yamllint` with `.yamllint.yml`                                                                  |
| `ci-actionlint` | `actionlint` on the workflows                                                                    |
| `sast-trivy`    | `trivy fs` dependency (dev dependencies included), misconfiguration and secret scan, HIGH and CRITICAL, baseline in `.trivyignore.yaml` |
| `sast-gitleaks` | `gitleaks` on the commits of the pull request                                                    |

Run them locally before you push:

```bash
npm ci --ignore-scripts
npx tsc --noEmit -p . && npm run build:webapp:watchparty && npm run build:webapp:webinar
git checkout -- .env.example scripts/extras
npm run lint:check && npm run pretty:check
docker run --rm -v "$PWD:/repo" -w /repo aquasec/trivy:0.77.0 fs --scanners vuln,misconfig,secret --severity HIGH,CRITICAL --include-dev-deps --ignorefile .trivyignore.yaml --skip-dirs node_modules --skip-dirs build .
docker run --rm -v "$PWD:/repo" -w /repo zricethezav/gitleaks:v8.30.1 git --log-opts="origin/epic/watchparty-studio..HEAD" /repo
```

## Content rules

- Never commit secrets: keys, tokens, filled `.env*` files, certificates or private keys.
- No internal links, customer names or environment details in code, docs, commit messages or pull
  request text.
