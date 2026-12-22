# Workflows Reference

## Multi-Store Contract

Store-aware workflows use the same resolution model:

- `SHOPIFY_STORE` accepts:
  - single store string: `store1` or `store1.myshopify.com`
  - JSON array: `["store1","store2"]` (must be valid JSON)
- Store-scoped values can be JSON objects keyed by slug or full host:
  - `{"store1":"123","store2":"456"}`
  - `{"store1.myshopify.com":"123","store2.myshopify.com":"456"}`
- Non-object values are treated as scalars and applied to all stores.
- Theme-id inputs also support the alias `live` (resolved to current main theme id at runtime).

Per-store variables and secrets:

- Instead of (or on top of) one JSON value, a store-scoped setting can be one variable per store:
  - named: `NAME__STORE_KEY`, e.g. `SHOPIFY_THEME_ID__PRODUCTION_ACME_US` for `production-acme-us.myshopify.com`
  - indexed: `NAME_N`, where `N` is the store's 1-based position in the store list the workflow fans out over
- `STORE_KEY` is the store slug (no `.myshopify.com`) upper-cased, with each run of non-alphanumerics replaced by `_`.
- For each store the order is: named → indexed → the JSON/scalar value the wrapper passes. An empty per-store variable is ignored.
- Secrets have always worked this way. Variables now do too, for every per-store value in the store matrix jobs and the JSON sync master store, except `THEME_ROOT` and `BUILD_INSTALL_COMMAND`, which stay repo-wide because `node_modules` is installed once and shared by every store.
- When a wrapper value falls back between names (e.g. `vars.SHOPIFY_PRODUCTION_THEME_ID || vars.SHOPIFY_THEME_ID`), the shared workflow checks the per-store forms of each name, in that order, before the passed value.
- Where per-store variables are read from:
  - `shopify-theme-deploy` and `shopify-theme-backup` matrix jobs declare the branch environment, so repository, organization **and** environment variables apply.
  - `shopify-theme-preview`, `shopify-theme-ci` and the JSON sync workflows run without an environment. Repository and organization variables apply directly. For environment-level ones, pass `env_vars: ${{ toJSON(vars) }}` from a wrapper job that declares the environment (the preview template's `resolve_env` job does this).
  - The `SHOPIFY_BACKUP` store filter runs before the matrix, so only repository/organization `SHOPIFY_BACKUP__STORE_KEY` variables apply to it.
- Prefer named over indexed: indexes follow list order, and the preview list (`SHOPIFY_PREVIEW_STORE`) can differ from `SHOPIFY_STORE`.

Resolution behavior:

- `shopify-theme-backup`, `shopify-theme-deploy`, `shopify-theme-backup-deploy`, `shopify-theme-preview`, and lighthouse in `shopify-theme-ci` run as store matrix jobs.
- `shopify-json-sync-production` and `shopify-json-sync-dev` use the first resolved store as the master source.

## Reusable Workflows

### `.github/workflows/github-warn-merge-conflicts.yml`

Purpose:

- Detect merge conflicts on PRs (and related branch activity).
- Create/update bot comments when conflict state changes.
- Fail the run when conflicts exist.

Inputs: none  
Secrets: none

### `.github/workflows/github-warn-possible-conflicts.yml`

Purpose:

- Scan active branches for probable overlap against the current branch.
- Open/update tracking issues with candidate conflict files and snippets.
- Reconcile and close stale tracking issues when the branch pair no longer overlaps or one branch has been deleted.

Inputs: none  
Secrets: none

### `.github/workflows/shopify-theme-backup.yml`

Purpose:

- Pull Shopify theme files and produce timestamped backups.
- Optionally upload backup zips to S3.

Inputs:

- `branch` (required)
- `SHOPIFY_STORE` (optional, but required at runtime)
- `SHOPIFY_THEME_ID` (required)
- `aws_region` (optional, default `us-west-2`)
- `aws_s3_bucket` (optional)

Secrets:

- `SHOPIFY_THEME_ACCESS_TOKEN` (required)
- `AWS_ACCESS_KEY_ID` (optional)
- `AWS_SECRET_ACCESS_KEY` (optional)

### `.github/workflows/shopify-theme-deploy.yml`

Purpose:

- Build/prepare theme output and deploy to Shopify.

Inputs:

- `branch` (required)
- `SHOPIFY_STORE` (optional, but required at runtime)
- `SHOPIFY_THEME_ID` (required)
- `theme_root` (optional, default repo root)
- `theme_src` (optional)
- `theme_dist` (optional)
- `build_install_command` (optional, default `npm ci`)
- `build_command` (optional, default `npx webpack --env target=${GITHUB_BRANCH}`)

Secrets:

- `SHOPIFY_THEME_ACCESS_TOKEN` (required)
- `VITALS_DEPLOY_HOOK` (optional; environment secret, `true` turns on the iamota Vitals step, anything else or unset leaves it off)
- `VITALS_DEPLOY_TOKEN` (optional; environment secret, the bearer token for iamota Vitals)

Notes:

- Uses `shopify-theme-prepare` to auto-resolve effective output path.
- `--allow-live` enabled only for production/prod branch names.
- Deletes are blocked by default; enabled only if commit message contains `[Allow Delete]`.
- **iamota Vitals (off by default):** when the branch environment sets `VITALS_DEPLOY_HOOK=true`, the last step (`vitals-deploy-notify`) tells [iamota Vitals](https://vitals.iamota.com) about each store pushed. If the pushed theme is the store's live theme, Vitals tests every tracked page and marks the deploy on its trends; otherwise it tests the pages on the pushed theme as a preview. Stores Vitals doesn't track are skipped with a notice. The step is `continue-on-error` with a 30 s call timeout, so it never fails a deploy.

### `.github/workflows/shopify-theme-ci.yml`

Purpose:

- Central CI pipeline for theme quality checks.

Inputs:

- Build roots: `theme_root`, `theme_src`, `theme_dist`, `build_install_command`, `build_command`
- Artifact retention: `ci_artifact_retention_days` (optional, default `1`; applies to transient CI handoff artifacts)
- Store metadata: `shopify_store`, `shopify_theme_id`
- Lighthouse mode: `lighthouse_align_with_production_json`
- Feature toggles: `run_theme_check`, `run_lint`, `run_test`, `run_lighthouse`
- Theme check tuning: `theme_check_fail_level`, `theme_check_config_path`, `theme_check_verbose`, `theme_check_auto_correct`
  `theme_check_fail_level` accepts Shopify values `error|suggestion|style` and aliases `warning->suggestion`, `info->style`.

Secrets:

- `SHOPIFY_THEME_ACCESS_TOKEN` (optional; needed for lighthouse alignment mode)
- `LHCI_GITHUB_APP_TOKEN` (optional; needed for lighthouse)

Notes:

- Prepare stage builds once; `theme_check`, `test`, and lighthouse consume the prepared output.
- Store-agnostic jobs run once; lighthouse runs per store when enabled.
- `ci_artifact_retention_days` controls retention for intermediate artifacts (`shopify-theme-ci-node-modules`, `shopify-theme-ci-root`) used to pass files between CI jobs.

### `.github/workflows/shopify-json-sync-production.yml`

Purpose:

- Pull JSON-oriented view of Shopify theme source.
- Sync remote JSON into `production_branch` and push commit when changed.

Inputs:

- `production_branch` (optional, default `production`)
- `theme_root` (optional, default repo root)
- `theme_src` (optional)
- `theme_pull_dir` (optional, default `_remote_theme`)
- `SHOPIFY_STORE` (optional, but required at runtime)
- `SHOPIFY_PRODUCTION_THEME_ID` (preferred)
- `SHOPIFY_THEME_ID` (fallback)

Secrets:

- `SHOPIFY_THEME_ACCESS_TOKEN` (required)
- `IAMOTA_ACTIONS_READ_TOKEN` (optional, for private helper checkout)

### `.github/workflows/shopify-json-sync-dev.yml`

Purpose:

- Keep a sync PR from `production_branch` to `default_branch` up to date.
- Reuse/open PRs titled `Shopify JSON Sync...` and attempt to enable auto-merge.

Inputs:

- `production_branch` (optional)
- `default_branch` (optional)
- `shopify_store` (optional metadata)
- `shopify_theme_id` (optional metadata)
- `shopify_theme_name` (optional metadata)

Secrets: none

Notes:

- Uses `gh` + `GITHUB_TOKEN`; caller must grant `contents: write` + `pull-requests: write`.
- Auto-merge success still depends on repository Actions permissions.

### `.github/workflows/shopify-theme-preview.yml`

Purpose:

- PR preview lifecycle per store: resolve/create preview theme, optional backup, build/push, comment sync, and cleanup on close.
- Two modes (`preview_mode`):
  - `auto` (input default, so existing wrappers keep working): previews build on every PR open/push.
  - `on_demand` (the trailhead template's default): previews build only when someone with write access comments `/preview` on the PR. Opening the PR posts a help comment instead.
- Comment commands work in both modes. The command must be the comment's first line:
  - `/preview`: build the previews, or update them with the latest commit (same themes and links).
  - `/preview fresh`: back up, delete and re-create them from the current live theme (new theme IDs).
  - `/preview stop`: delete them.
  - `/preview help`: reply with the help comment.
- The bot reacts 👀 when it starts, then 🚀 on success, or 😕 with a link to the run on failure. Commands from users without write access, on closed PRs, or on PRs from forks get a reply explaining why nothing ran.
- In `on_demand` mode previews don't update on push. The summary comment shows the commit they were built from, and a collapsed "Preview commands" section lists the commands.
- Comment commands need the wrapper on the default branch, with an `issue_comment` trigger and a job that looks up the PR's base branch for `resolve_env`. See the trailhead template, or [the consumer setup example](./consumer-setup.md#example-pr-preview).

Inputs:

- `production_branch` (optional)
- `theme_root`, `theme_src`, `theme_dist`
- `build_install_command`, `build_command`
- `enable_preview_backup`
- `aws_region`, `aws_s3_bucket`
- `shopify_ignore`
- `SHOPIFY_STORE`
- `SHOPIFY_THEME_ID` (optional metadata)
- `SHOPIFY_PRODUCTION_THEME_ID` (fallback source)
- `SHOPIFY_PREVIEW_BASE_THEME_ID` (preferred source/base)
- `SHOPIFY_PREVIEW_STORE` (optional; stores to preview on instead of `SHOPIFY_STORE`. Falls back to the `SHOPIFY_PREVIEW_STORE` variable from `env_vars`, then repo/org, then `SHOPIFY_STORE`)
- `env_vars` (optional; `toJSON(vars)` from the wrapper's environment job, for environment-level per-store overrides and `SHOPIFY_PREVIEW_STORE`)
- `preview_mode` (optional; `auto` (default) or `on_demand`)
- `preview_command` (optional; default `/preview`)

Secrets:

- `SHOPIFY_THEME_ACCESS_TOKEN` (required)
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (optional)
- `IAMOTA_ACTIONS_READ_TOKEN` (optional)

Notes:

- Per-store marker comments prevent cross-store preview ID collisions.
- Cleanup (on close or `/preview stop`) rewrites the summary comment with every store's result and empties its markers, so the next preview creates new themes. It runs only when the PR has previews.
- Only runs that do work share the PR's concurrency group, so an ordinary comment, or a push in `on_demand` mode, doesn't cancel a preview that's building.
- Cleanup tolerates missing/deleted preview themes.

### `.github/workflows/shopify-warn-locale-edits.yml`

Purpose:

- Guard PRs touching locale JSON files.

Inputs:

- `ack_label` (optional, default `I will manually deploy locales`)

Secrets:

- `IAMOTA_ACTIONS_READ_TOKEN` (optional)

### `.github/workflows/shopify-warn-theme-settings-edits.yml`

Purpose:

- Guard PRs touching `config/settings_data.json`.

Inputs:

- `ack_label` (optional, default `I will manually deploy theme settings`)

Secrets:

- `IAMOTA_ACTIONS_READ_TOKEN` (optional)

## App Deploy Workflows

These deploy Shopify **apps** (not themes). Unlike the theme workflows, per-environment
structural config (app `client_id`, `application_url`, scopes, Fly app/region) lives in
committed `shopify.app.<env>.toml` / `fly.<env>.toml` files selected by `--config`, not in
GitHub Variables. GitHub Environments supply only the secrets. Branch-per-environment: the
caller passes `branch`, which pins the GitHub Environment of the same name. See iamota-ai
`instructions/dev/ci-cd.md`.

### `.github/workflows/shopify-app-deploy.yml`

Purpose:

- Publish a new Shopify app version (extensions + `shopify.app.toml` config) via `shopify app deploy`.

Inputs:

- `branch` (required) — pins the GitHub Environment and concurrency group.
- `config` (optional, default empty) — Shopify config name passed to `--config` (selects `shopify.app.<config>.toml`). Empty = single-environment app (uses committed `shopify.app.toml`). Multi-environment apps pass the branch name.
- `working_directory` (optional, default `.`)
- `install_command` (optional, default `npm install`) — `npm install`, not `npm ci` (Windows-generated lockfile + platform-specific optional deps).
- `node_version` (optional, default `24` — see [node-version.md](node-version.md))
- `cli_version` (optional; overrides `vars.SHOPIFY_CLI_VERSION`, otherwise defaults to `latest`)
- `allow_updates` (optional, default `true`) — passes `--allow-updates` so the deploy doesn't stall on a CI confirmation prompt. Set `false` to require manual approval — the deploy then fails non-interactively instead of applying updates unattended.
- `allow_deletes` (optional, default `true`) — passes `--allow-deletes` so the deploy doesn't stall on a CI confirmation prompt. Set `false` for an app where accidental extension deletion is a real risk — the deploy then fails non-interactively instead of deleting anything unattended.

Secrets:

- `SHOPIFY_APP_AUTOMATION_TOKEN` (optional) — **preferred.** App-scoped automation token; authorizes non-interactive deploy with least privilege. At least one of this or `SHOPIFY_CLI_PARTNERS_TOKEN` is required — the job errors if both are empty.
- `SHOPIFY_CLI_PARTNERS_TOKEN` (optional) — legacy fallback, used only when `SHOPIFY_APP_AUTOMATION_TOKEN` is absent. Partner-org-wide CLI token.
- `SHOPIFY_API_KEY` (optional) — the app's `client_id`.

Notes:

- Stamps each app version with `--source-control-url` (commit) and a sanitized `--message` (commit message), so Partner Dashboard version history links back to the exact commit.
- `--allow-updates` and `--allow-deletes` skip the interactive confirmation (required for CI) — toggle either off via the matching input for an app that needs manual sign-off on that class of change.

### `.github/workflows/fly-deploy.yml`

Purpose:

- Deploy a Fly.io-hosted app via `flyctl deploy --remote-only`.

Inputs:

- `branch` (required) — the environment being deployed; names the GitHub Environment whose secrets the job uses (branch-per-environment, normally `github.ref_name`).
- `config` (optional, default empty) — environment token selecting `fly.<config>.toml` via `--config`. Empty = single-environment app (uses committed `fly.toml`). Multi-environment apps pass the branch name.
- `ref` (optional, default empty) — git ref to check out and build; empty = the commit that triggered the run. Set it when the run's ref isn't the code to deploy, e.g. a `repository_dispatch` (always on the default branch) deploying `dev`.
- `app` (optional, default empty) — Fly app passed to `--app`; empty = the `app` in the selected toml.
- `ha` (optional, default `true`) — `false` passes `--ha=false` (no standby machine), for apps that keep state in memory.
- `build_args` (optional) — Docker build args, one `KEY=VALUE` per line, each passed as `--build-arg` (never through a shell).
- `artifact` / `artifact_path` (optional, default empty / `.`) — an artifact a caller job uploaded in the same run, extracted after checkout and before the build (e.g. content staged from another repo).
- `cancel_in_progress` (optional boolean, default `true`) — cancel an in-flight deploy of the same environment when a newer one starts; `false` for deploys that must finish in order (blue-green).
- `remote_only` (optional, default `true`) — build on Fly's remote builder (no local Docker daemon).
- `dockerhub_login` (optional, default `false`) — add a Docker Hub login step; set only when remote builds hit Docker Hub's anonymous pull rate limit.
- `dockerhub_username` (optional) — pair with the `DOCKERHUB_TOKEN` secret.
- `flyctl_version` (optional, default pinned, currently `0.4.118`) — flyctl CLI version; never `latest`.

Secrets (pass explicitly, never `secrets: inherit`; each is exposed only to the step that uses it):

- `FLY_API_TOKEN` (required) — Fly deploy token scoped to the app.
- `SHOPIFY_API_KEY` (optional) — staged as a Fly secret for OAuth.
- `SHOPIFY_API_SECRET` (optional) — staged as a Fly secret for OAuth.
- `DOCKERHUB_TOKEN` (optional) — only when `dockerhub_login` is enabled.

Notes:

- Each environment's `FLY_API_TOKEN` is a deploy token scoped to that environment's Fly app (`fly tokens create deploy -a <app> -n github-actions-<env> -x 8760h`), stored in that GitHub Environment — never an org token or a repo-level secret shared across environments.
- Stages **only** the two universal Shopify secrets (`SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`) with `--stage`, so the app restarts once on the following `deploy`. App-specific runtime secrets (Stripe, Google, etc.) persist on the Fly app once set — set them once at provisioning with `fly secrets set`; they do not need re-staging on every deploy.
- A failed `deploy_shopify` does not roll back `deploy_fly` — the two jobs are independent by default. Add `needs: [deploy_shopify]` in the wrapper to gate Fly on a successful Shopify deploy.
- The steps live in the composite action `.github/actions/fly-deploy`, shared with `fly-deploy-github-packages.yml`.

### `.github/workflows/fly-deploy-github-packages.yml`

Purpose:

- `fly-deploy.yml` for images that install private `@iamota/*` packages from GitHub Packages: the same inputs and secrets, and the job also gets `packages: read`.

Notes:

- The job's own `GITHUB_TOKEN` is passed to the Docker build as the build secret `npm_token`; the Dockerfile reads it with `RUN --mount=type=secret,id=npm_token ...`. No token secret to pass.
- The caller grants `packages: read` (workflow or job `permissions`), and each package grants the caller repo read access (package settings → Manage Actions access).
- It's a separate workflow, not an input on `fly-deploy.yml`, because a job's permissions can't be conditional and GitHub fails a run (`startup_failure`) whose callee asks for more than the caller grants, even for a job that would be skipped. Existing `fly-deploy.yml` callers grant only `contents: read`.

## AWS Deploy Workflows

### `.github/workflows/aws-lambda-deploy.yml`

Purpose:

- Deploy every function in a `<client>-lambda` repo (`functions/<FunctionName>/`, shared helpers in `common/`) to AWS Lambda, one matrix job per function.
- Per function: copy `common/` in as `<function>/common`, install, zip, `update-function-code`, set the runtime on `$LATEST` if it differs, `publish-version` (described by the commit SHA, pinned with `--code-sha256`), then create or move the branch's aliases.

Inputs:

- `branch` (required) — `github.ref_name`. Pins the GitHub Environment and picks the default aliases: `dev` → `:dev`; `production`/`prod` → `:prod` and `:production`.
- `aliases` (optional) — space-separated aliases overriding that mapping (needed for any other branch name).
- `functions_dir` (optional, default `functions`) — one subfolder per function, named exactly as the Lambda function.
- `functions` (optional) — space-separated subset to deploy; default all.
- `common_dir` (optional, default `common`) — shared helpers copied into each function; skipped when empty or missing.
- `install_command` (optional, default `npm ci --no-audit --no-fund`) — run in each function folder. A function with a `package.json` must commit its `package-lock.json`.
- `test_command` (optional) — run once at the repo root before anything deploys (e.g. `node --test test/*.test.js`); a failure stops every deploy.
- `lambda_runtime` (optional, default `nodejs24.x`) — empty to leave each function's runtime alone.
- `node_version` (optional, default `24`).
- `aws_region` (optional) — defaults to `vars.AWS_REGION`, then `us-west-2`.
- `aws_role_arn` (optional) — role assumed through GitHub OIDC. Preferred over access keys.

Secrets (pass explicitly, never `secrets: inherit`; omit both when using `aws_role_arn`):

- `AWS_ACCESS_KEY_ID` (optional)
- `AWS_SECRET_ACCESS_KEY` (optional)

Notes:

- The calling job must grant `contents: read` and `id-token: write` (the deploy job requests `id-token` for OIDC even when keys are used).
- Only ships code. Functions, aliases, queues, routes and roles are created beforehand by iamota-kit's `tools/aws` scripts; a missing function fails the job with a pointer to them.
- Runs queue per repo and branch instead of cancelling, so a deploy is never stopped halfway through moving aliases. `fail-fast` is off: one failing function doesn't stop the others.
- Each job writes the alias moves (previous → new version) and a rollback command to the run summary. Versions are never deleted; roll back by pointing the alias at the previous one.
- Deploy identity permissions: `lambda:GetFunction`, `UpdateFunctionCode`, `GetFunctionConfiguration`, `UpdateFunctionConfiguration` (runtime), `PublishVersion`, `GetAlias`, `CreateAlias`, `UpdateAlias` on the repo's function ARNs.

## Claude Plugins

### `.github/workflows/claude-plugins-ci.yml`

Purpose:

- Validate a Claude plugin marketplace repository (the layout claude.ai organization sync reads), such as `iamota/iamota-ai-plugins`.
- Runs the `claude-plugins-validate` action: the `@iamota/claude-plugin-schema` checks plus `claude plugin validate --strict` on the marketplace and every plugin.

Inputs:

- `path` (optional, default `.`) — marketplace repository root.
- `node_version` (optional, default `24`).
- `claude_code_version` (optional, default `latest`).
- `require_version_bump` (optional, default `true`) — on pull requests, a plugin whose files changed must bump its `plugin.json` version.

Secrets: none

Notes:

- Checks out with `fetch-depth: 0` so the version-bump check can diff against the PR base branch.
- Declares `packages: read`: the action installs `@iamota/claude-plugin-schema` from GitHub Packages with the job's `GITHUB_TOKEN` (as `NODE_AUTH_TOKEN`). The calling workflow must grant `packages: read` too.
- `claude plugin validate` needs no Anthropic credentials.

## Package Publishing

### `.github/workflows/github-npm-publish.yml`

Purpose:

- Publish a scoped npm package to GitHub Packages (`npm.pkg.github.com`) as a private, org-scoped package.

Package visibility follows the source repository — a private `iamota` repo produces a
package only org members can install. There is no `--access` flag involved, and nothing is
published to the public npm registry. Consumers install it with an `@iamota:registry`
entry in their `.npmrc` plus a token carrying `read:packages`.

Inputs:

- `scope` (optional, default `@iamota`) — package.json `name` must be `<scope>/...` or the job fails before publishing.
- `registry_url` (optional, default `https://npm.pkg.github.com`)
- `working_directory` (optional, default `.`)
- `ref` (optional, default empty) — git ref to check out and publish. Empty uses the triggering ref. Set it when an upstream job created the commit to publish (e.g. the tag from `release-semver-tags`).
- `expected_version` (optional, default empty) — when set, package.json `version` must equal it (leading `v` optional). Asserts the version an upstream job computed actually landed in the checkout.
- `install_command` (optional, default `npm ci --ignore-scripts`) — runs in the unprivileged build job. The default requires a committed lockfile. An override such as `npm install` still works but warns: it loses the lockfile pin and runs dependency install scripts.
- `node_version` (optional, default `24` — see [node-version.md](node-version.md))
- `run_test` (optional, default `true`) — runs `npm test`; skipped when the package has no test script.
- `run_build` (optional, default `false`) — runs `npm run build`; skipped when the package has no build script.
- `verify_version_matches_tag` (optional, default `true`) — on a release/tag trigger, requires package.json `version` to equal the tag (leading `v` optional). Non-tag triggers skip the check.
- `skip_if_published` (optional, default `true`) — exits green instead of failing on the registry's 409 when the version already exists.
- `dry_run` (optional, default `false`) — `npm publish --dry-run`; packs and validates, publishes nothing.

Secrets:

- `NPM_PUBLISH_TOKEN` (optional) — override token. Leave unset for the normal case; the run's `GITHUB_TOKEN` authenticates the publish. Set it only to reach a registry the run token cannot. Pass it explicitly, never via `secrets: inherit`.

Notes:

- The caller **must** grant `permissions: packages: write` (plus `contents: read`) on the calling job — that is what replaces the classic PAT with `write:packages` used by older per-repo publish workflows.
- The scope guard runs before any publish attempt, so a package renamed out of `@iamota` fails loudly rather than resolving to a different registry.
- Re-running a release is safe: the already-published check short-circuits before build, test, and publish.
- Two jobs: `build` (contents: read, packages: read) checks out, installs, builds, tests and `npm pack --ignore-scripts`es the tarball; `publish` (packages: write) has no checkout or install, verifies the tarball's sha256 against the build job's and runs `npm publish <tarball> --ignore-scripts`, with `NODE_AUTH_TOKEN` on that step only. Package code never runs while the write token exists.
- Because publish runs no lifecycle scripts, `prepublishOnly`/`prepack`/`prepare` hooks do not run. Use `run_build: true` (the package's `build` script) instead.
- No provenance: npm `--provenance` is supported only by registry.npmjs.org, not GitHub Packages, and artifact attestations for private repositories need GitHub Enterprise Cloud. The tarball sha256 is in the run summary.

## Internal Validation

### `.github/workflows/github-actions-lint.yml`

Purpose:

- Runs `actionlint` and `node --check` on `.github/scripts/**/*.mjs` for this repo.

## Release Tagging

### `.github/workflows/release-semver-tags.yml`

Purpose:

- Auto-tag pushes on release branches named `v<major>.<minor>`.
- Create immutable patch tags (`v1.0.0`, `v1.0.1`, ...).
- Move floating line tag (`v1.0`) to latest patch in that line.
- Move floating major tag (`v1`) to highest semantic version across all `v1.*.*` tags.
- Optionally bump `package.json` to the computed version and tag that commit, so an npm package and its tag cannot drift.

Runs two ways: directly on pushes to **this** repo's release branches, and as a
reusable workflow (`workflow_call`) for consumer repos adopting the same
release-line model.

Inputs (reusable calls only — `on: push` runs use the defaults):

- `bump_package_version` (optional, default `"false"`) — rewrite `package.json` + lockfile to the computed version, commit to the release branch, and tag that commit.
- `working_directory` (optional, default `.`) — where `package.json` lives; used only when bumping.
- `run_ref_guard` (optional, default `"true"`) — run the internal `@vN` ref guard. Skipped automatically when the guard script is absent, so consumer repos can leave it alone.
- `node_version` (optional, default `24` — see [node-version.md](node-version.md)) — used only when bumping.

Inputs are typed `string` rather than `boolean`: the `inputs` context is empty on
a `push` trigger, so the workflow reads them as `inputs.x || 'default'`, which
only works for a string.

Outputs:

- `tagged` — `"true"` when a tag was created or refreshed (empty when the branch name did not validate).
- `version` — computed version, no leading `v` (e.g. `2.0.1`).
- `tag` — immutable patch tag (e.g. `v2.0.1`).
- `line_tag` / `major_tag` — the floating tags that were moved (e.g. `v2.0`, `v2`).
- `sha` — commit the immutable tag points at; the bump commit when bumping.

Secrets: none

Notes:

- Runs on pushes to branches matching `v*.*` and `release/v*.*`; validation enforces canonical `v<major>.<minor>`. A non-matching branch is skipped, not failed, and leaves `tagged` empty.
- Patch numbers come from existing **tags** on the line, not from `package.json` — a line with no tags yet starts at `.0`.
- Ship a minor or major by cutting a new line branch (`release/v2.1`), not by editing a version by hand.
- The bump commit is pushed with `GITHUB_TOKEN`, which does not retrigger workflows; its message also carries `[skip ci]`.
- Re-running on an unchanged commit is safe: an existing immutable tag is left alone and the floating tags are simply re-pointed.
- Runs the release ref guard before tagging and fails when internal `@vN` refs conflict with the branch major, creating/updating a repository issue with file/line details.
- Needs `contents: write` to create immutable tags, force-update floating tags, and push the bump commit — a calling job must grant it.
