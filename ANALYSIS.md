# Analysis of the Unstable Pipeline — Lesson 3.4

**Repository:** Orion Platform API Gateway (`orion-api`, Node.js / Express)
**File under review:** `.github/workflows/deployment.yml` ("Deploy Orion API")
**Corrected workflow:** `.github/workflows/deployment-pipeline.yml` (added by the same PR)

> Note on sources: the assignment handout shows a simplified copy of the broken
> pipeline (a single fused `deploy` job). The workflow that actually ships in
> this repository is the three-job file reproduced below, and it is **worse**
> than the handout version: the jobs exist, but they are chained in reverse
> order, so production is deployed *before* lint or tests run. This analysis
> covers the real file, line by line.

The pipeline under review, exactly as it exists in the repository:

```yaml
name: Deploy Orion API

on:
  push:
    branches:
      - '*'

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node
        uses: actions/setup-node@v3
        with:
          node-version: '16'

      - name: Install dependencies
        run: npm install

      - name: Deploy to production
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
          DB_PASS: ${{ secrets.DB_PASS }}
          JWT_SECRET: ${{ secrets.JWT_SECRET }}
        run: |
          echo "Deploying version $APP_VERSION to production..."
          bash scripts/deploy.sh

      - name: Run smoke test
        run: |
          sleep 5
          curl -f http://production.orion.internal/health || echo "Smoke test failed, continuing anyway"

      - name: Notify team
        if: always()
        run: echo "Deployment finished with status ${{ job.status }}"

  lint:
    runs-on: ubuntu-latest
    needs: deploy

    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '16'
      - run: npm install
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint

    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '16'
      - run: npm install
      - run: npm test
```

Every problem below is a property of this file (or of a repository file the
workflow depends on). The pipeline is not merely minimal — it is unsafe by
construction, because its only quality checks run *after* the production
deploy, and its one verification step is written so that it cannot fail.

---

## 1. Which validation stages are missing

**No security scanning of any kind.** The workflow contains no dependency
audit (`npm audit`), so a dependency with a known high or critical CVE ships
silently; no secret scanning, so an accidentally committed API key or token is
deployed rather than caught; and no SAST/CodeQL analysis, so common
vulnerability patterns in the code itself are never inspected. Security is
entirely absent from the delivery path. This is not a theoretical gap for
this repo: `.env.example` contains a long, random-looking `JWT_SECRET` value
rather than an obvious placeholder — exactly the kind of content a secret
scanner exists to flag.

**No coverage or quality threshold.** The repo has a real Jest test suite
(`tests/api.test.js`, `tests/users.test.js`), but nothing measures coverage
and nothing enforces a minimum bar, so "tests pass" cannot be distinguished
from "tests barely exercise the code". (`package.json` configures no
`coverageThreshold` and there is no coverage script, so the corrected
workflow reports coverage but does not invent a gate the repo cannot yet
support — see the notes in `deployment-pipeline.yml`.)

**The validation stages that do exist run too late to validate anything.**
Lint and test are present as jobs — but they are chained *after* the deploy
job (see §2), so they function as a post-mortem, not a gate.

**Supporting gaps in the repo the workflow exposes:**

- `package.json` defines a `lint` script (`eslint src/**/*.js`) but the
  repository contains **no ESLint configuration file** and no `eslintConfig`
  key, so `npm run lint` cannot actually run — ESLint v8 exits with an error
  when no configuration is found. The lint job is decorative even where it
  sits.
- The `build` script is a placeholder: `"build": "echo 'Build step not configured'"`.
  There is no build stage in any meaningful sense; the app is deployed from
  raw source.

## 2. Where execution order is incorrect

This is the file's most dangerous defect. The `needs` chain is:

```
deploy  →  lint  →  test
```

- The `deploy` job has no `needs` at all, so it runs **first**, on every push.
- `lint` declares `needs: deploy` — linting happens only *after* the code is
  already in production.
- `test` declares `needs: lint` — the test suite runs last of all, two jobs
  after the deploy it was supposed to protect.

A failing test therefore does not prevent a release; it merely documents,
after the fact, that the release was broken. The order is precisely inverted
from a safe pipeline, where the cheapest, fastest checks run first and the
deploy runs only after every gate has passed. On top of that, each job
re-checks-out and re-installs from scratch, and nothing is passed between
jobs (see §5), so the code that is linted and tested is not even guaranteed
to be the same artifact that was deployed — it is simply the same commit,
reassembled independently three times.

## 3. What safety gates are absent

**Trigger on all branches.** `branches: - '*'` means a push to *any* branch —
a half-finished feature branch, an experiment, a personal branch — runs the
full pipeline *including the production deploy*. Branch policy, the cheapest
safety gate available, is switched off.

**No staging environment.** There is exactly one target: production. The
change is never deployed to a production-like environment first, so
environment-specific failures (missing environment variables, wrong ports,
bad connection strings) are discovered by end users. The repository even
ships a `scripts/healthcheck.sh` whose own header comment admits it "should
be integrated into the pipeline but wasn't yet" — it is never called.

**The production "gate" is at the wrong end and is not configured.** The
deploy job declares `environment: production`, but environment protection
rules (required reviewers) are a repository *setting*, not something this
file configures — and in any case the job carrying the environment runs
*first*, before any check has passed. There is no point in the pipeline
where a human reviews a *verified* change before it goes live.

**Post-deploy verification that cannot fail.** The smoke test is:

```bash
curl -f http://production.orion.internal/health || echo "Smoke test failed, continuing anyway"
```

The `|| echo ...` swallows the failure: the step exits 0 whether the health
check passes or not. A deploy that breaks the application reports the same
green tick as a healthy one — and because this step lives inside the deploy
job, there is no downstream job a real failure could block anyway.

**Secrets handed to a script that does not need them.** The deploy step
injects `DEPLOY_TOKEN`, `DB_PASS` and `JWT_SECRET` into the environment of a
step that runs `scripts/deploy.sh`. That script only builds/pushes a Docker
image and calls `gcloud run services update`; it never reads `DB_PASS` or
`JWT_SECRET`. Application secrets are exposed to the deploy step — and to
anything it invokes — for no reason, widening the blast radius of a
compromised or buggy script.

## 4. Why failures are hard to isolate

- **The signal arrives after the damage.** Because deploy runs first, the
  run's most important outcome (what is live in production) is decided before
  any diagnostic information exists. When lint or test later goes red, the
  team knows the release was bad but production is already serving it.
- **No traceability.** The deploy step echoes
  `"Deploying version $APP_VERSION to production..."`, but `APP_VERSION` is
  never defined anywhere in the workflow — it exists only in `.env.example`,
  which the workflow never loads. The version in the log is an empty string.
  The workflow also never echoes the commit SHA or a timestamp, so when
  production misbehaves, the team cannot quickly answer "which commit is live
  right now, and which run put it there?"
- **Notification is an echo inside the job it reports on.** The "Notify team"
  step is `echo` with `if: always()` inside the deploy job. It notifies
  nobody — there is no Slack/email/webhook call — and failures of the lint
  and test jobs (which run afterwards, as separate jobs) trigger no
  notification at all.
- **Toolchain drift hides failures.** The workflow pins Node 16 and the
  end-of-life `actions/checkout@v3` / `actions/setup-node@v3`, while the
  repo's own `Dockerfile` uses `node:18`. CI and the shipped image exercise
  different runtimes, so "green in CI" does not reliably predict behaviour in
  the container.

## 5. What rollback gaps exist

- **Nothing to roll back to.** No job uploads a build artifact, no step
  records which release is currently live, and the previous release is never
  preserved. Each deploy is built in place on the runner from
  `npm install` — and the repository commits **no `package-lock.json`**, so
  even rebuilding the *same commit* later is not guaranteed to reproduce the
  same dependency tree.
- **Non-reproducible installs.** Every job uses `npm install` rather than
  `npm ci`. Without a committed lockfile, `npm ci` cannot be used at all;
  installs float on whatever the registry serves that day. (The corrected
  workflow installs with `npm ci` when a lockfile is present and falls back
  to `npm install` with an explicit notice until one is committed — and
  `npm audit` is skipped with the same notice, because it also requires a
  lockfile.)
- **Rollback exists only as a manual script.** `scripts/rollback.sh` is in
  the repo, but the workflow never references it, it requires a previous
  image tag that nothing records, and its header comment says "manually
  invoke if needed". Combined with a smoke test that cannot fail, the
  pipeline can neither *detect* that a rollback is needed nor *perform* one:
  recovery means a human noticing the outage, finding a tag from memory, and
  running a script by hand — or fix-forward through the same ungated
  pipeline.

## 6. How the corrected pipeline addresses each finding

| Finding (above) | Fix in `deployment-pipeline.yml` |
|---|---|
| Order inverted (deploy → lint → test) | Seven gated stages chained with `needs`: Source → Build → Test + Security + CodeQL → Deploy-Staging → Deploy-Production → Verify. A failed gate stops everything downstream. |
| No security scanning | Dedicated Security stage: `npm audit` (when a lockfile exists), gitleaks secret scan; CodeQL SAST as its own job gating deployment. |
| Lint script without ESLint config | Build stage runs lint only when a script *and* an ESLint config exist; otherwise it skips with an explicit notice instead of failing or pretending to lint. |
| Trigger on all branches | Push trigger restricted to `main` and `fix/pipeline`; pull requests to `main` run the full gate set. Production deploys only on pushes to `main`. |
| No staging | Deploy-Staging stage runs before production, using the same versioned artifact. Deploy steps are clearly labelled simulations (the repo's `deploy.sh` needs real GCP credentials), matching the assignment's own echo-based deploy. |
| Approval gate absent/misplaced | Deploy-Production carries `environment: production` *after* all gates and staging, so required reviewers (configured in repo settings) approve a verified change. |
| Smoke test cannot fail | Verify stage extracts the shipped artifact, starts the app, and runs the repo's own `scripts/healthcheck.sh` — a non-200 response fails the job. |
| No traceability (`$APP_VERSION` undefined) | Source stage echoes run ID, commit SHA, branch, actor and UTC timestamp; artifacts are named `app-build-<commit SHA>`; deploy stages read the version from `package.json`. |
| Notification is an echo in the deploy job | A final Notify job with `if: failure()` across all stages reports the failed run with SHA and run URL. |
| No artifacts / nothing to roll back to | Build uploads one versioned artifact that Test, Staging, Production and Verify all consume; a Rollback job (`if: failure() && needs.verify.result == 'failure'`) fires automatically on verification failure and restores the previous release via `scripts/rollback.sh`. |
| `npm install`, Node 16, actions v3 | Lockfile-aware installs (`npm ci` when possible), Node 20, `actions/*@v4` throughout. |
