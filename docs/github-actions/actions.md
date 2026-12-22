# Composite Actions Reference

## GitHub Helpers

### `.github/actions/github-pr-comment-add/action.yml`

Adds a new PR comment.

Inputs:

- `repo` (required)
- `pr` (required)
- `body` (required)
- `scripts_root` (optional, default `.iamota-actions/.github/scripts/github`)

### `.github/actions/github-pr-comment-marker-get/action.yml`

Reads latest marker comment and extracts values.

Inputs:

- `repo` (required)
- `pr` (required)
- `marker` (required)
- `extract_regex` (optional)
- `refresh_after_comments` (optional)
- `scripts_root` (optional)

Outputs:

- `extracted_value`
- `should_refresh`
- `newer_comment_count`
- `raw_output`

### `.github/actions/github-pr-preview-request/action.yml`

Decides what a theme preview run should do for the triggering `pull_request` or `issue_comment` event. It posts nothing unless `acknowledge` is `true`.

Inputs:

- `mode` (optional; `auto` or `on_demand`, default `auto`)
- `command` (optional; default `/preview`)
- `acknowledge` (optional; default `false`). When `true`, reacts 👀 on a `/preview` comment that will build or delete previews. Wrappers set it so the reaction appears in the first job rather than after `resolve_env`. Needs `pull-requests: write`.
- `token` (optional; default `github.token`)

Outputs:

- `action`: `preview`, `cleanup`, `help`, `reply` or `skip`
- `reason`: why. For `reply`, the message to post
- `mode`, `fresh` (`true` for `/preview fresh`)
- `pr_number`, `head_ref`, `head_sha`, `base_ref`, `base_sha`
- `checkout_ref`: empty on `pull_request` (checkout's default merge ref), the head SHA on `issue_comment`
- `comment_id`, `requested_by`

Checks commenter write access, closed PRs and fork PRs, and on close only cleans up when previews exist. Wrappers use it to find the PR's base branch for `resolve_env`, because comment events don't carry it.

### `.github/actions/github-pr-comment-marker-set/action.yml`

Creates/updates marker comment (or refreshes by threshold).

Inputs:

- `repo` (required)
- `pr` (required)
- `marker` (required)
- `body` (required)
- `refresh_after_comments` (optional)
- `scripts_root` (optional)

## Shopify Helpers

### `.github/actions/shopify-cli-install/action.yml`

Sets up Node and installs Shopify CLI.

Inputs:

- `node_version` (optional, default `24` — see [node-version.md](node-version.md))
- `cli_version` (optional; falls back to the `SHOPIFY_CLI_VERSION` environment variable, then `latest`)

Reusable workflows pass the caller's `vars.SHOPIFY_CLI_VERSION` (organization/repository/environment variable) to this input. When using the composite action directly, pass `cli_version: ${{ vars.SHOPIFY_CLI_VERSION }}` or set the environment variable. An explicit input takes precedence. Installation logs show the requested and installed versions.

### `.github/actions/shopify-theme-pull/action.yml`

Pulls theme files from Shopify.

Inputs:

- `store` (required)
- `theme_id` (required)
- `token` (required)
- `path` (optional, default `./backup`)
- `nodelete` (optional `0`/`1`, default `1`)
- `ignore_csv` (optional comma-separated globs)

Notes:

- `theme_id` supports literal IDs or `live` (resolved to current main theme id).

### `.github/actions/shopify-theme-push/action.yml`

Pushes theme files to Shopify.

Inputs:

- `store` (required)
- `theme_id` (required)
- `token` (required)
- `path` (optional, default `./dist`)
- `allow_live` (optional `0`/`1`, default `0`)
- `nodelete` (optional `0`/`1`, default `1`)
- `ignore` (optional)
- `json` (optional `0`/`1`, default `0`)

Notes:

- `theme_id` supports literal IDs or `live` (resolved to current main theme id).

Outputs:

- `raw_json` (when `json=1`)
- `preview_url` (when available)

### `.github/actions/vitals-deploy-notify/action.yml`

Tells iamota Vitals a theme was pushed (`POST /hooks/deploy`). Used by `shopify-theme-deploy.yml` when `VITALS_DEPLOY_HOOK=true`.

Inputs:

- `vitals_token` (required; the `VITALS_DEPLOY_TOKEN` secret)
- `store` (required; handle or `.myshopify.com`)
- `theme_id` (required; an id or `live`)
- `shopify_token` (required; theme access token, used only to ask Shopify which theme is live)
- `branch` (required)
- `vitals_url` (optional, default `https://vitals.iamota.com`)

Notes:

- Sends `live: true` only when the pushed theme is the store's live theme right now; `ALLOW_LIVE` alone doesn't count.
- Never fails: a missing token, an unknown store or a Vitals outage is a `::notice`. Writes one line to the job summary on success.

Outputs:

- `response` (Vitals' JSON answer; empty when the call failed)

### `.github/actions/shopify-theme-backup/action.yml`

Backs up a theme and optionally zips output.

Inputs:

- `store` (required)
- `theme_id` (required)
- `token` (required)
- `output_dir` (optional, default `./backup`)
- `zip_output` (optional)

Notes:

- `theme_id` supports literal IDs or `live` (resolved to current main theme id).

### `.github/actions/shopify-theme-create/action.yml`

Duplicates a base theme into a new preview theme.

Inputs:

- `store` (required)
- `base_theme_id` (required)
- `token` (required)
- `name` (required)

Outputs:

- `theme_id`

Notes:

- `base_theme_id` supports literal IDs or `live` (resolved to current main theme id).

### `.github/actions/shopify-theme-delete/action.yml`

Deletes a theme by ID.

Inputs:

- `store` (required)
- `theme_id` (required)
- `token` (required)
- `ignore_not_found` (optional, default `false`)

Outputs:

- `status` (`deleted` or `missing`)

Notes:

- `theme_id` supports literal IDs or `live` (resolved to current main theme id).

### `.github/actions/shopify-theme-check/action.yml`

Runs `shopify theme check`.

Inputs:

- `path` (required)
- `fail_level` (optional, default `error`)
- `config_path` (optional)
- `verbose` (optional `true`/`false`)
- `auto_correct` (optional `true`/`false`)

### `.github/actions/shopify-theme-prepare/action.yml`

Runs self-aware install/build and resolves effective theme output path.

Inputs:

- `theme_root` (optional, default repo root)
- `theme_src` (optional; defaults to `theme_root` for subfolder themes, otherwise `src` when present, otherwise repo root)
- `theme_dist` (optional)
- `build_install_command` (optional)
- `build_command` (optional)

Outputs:

- `theme_root_effective`
- `theme_src_effective`
- `theme_dist_effective`
- `webpack_ran`
- `npm_install_ran`

### `.github/actions/shopify-theme-lighthouse/action.yml`

Runs Shopify Lighthouse CI action.

Inputs:

- `access_token` (required)
- `store` (required)
- `lhci_github_app_token` (required)
- `theme_root` (required)

### `.github/actions/shopify-multistore-matrix/action.yml`

Builds normalized store matrix from a single store string or JSON array.

Inputs:

- `stores` (required)
- `allow_empty` (optional, default `false`)

Outputs:

- `stores_json`
- `matrix_json`
- `first_store`

### `.github/actions/shopify-multistore-resolve-value/action.yml`

Resolves a value for a specific store: a per-store named (`NAME__STORE_KEY`) or indexed (`NAME_N`) variable when `names` is given and `multistore-vars-load` ran earlier in the job, otherwise the scalar or store-keyed JSON `raw` value.

Inputs:

- `store` (required)
- `raw` (optional)
- `names` (optional; variable base names, space/comma separated, checked in order)
- `store_index` (optional; 1-based store index for `NAME_N`)

Outputs:

- `value`
- `source` (`named`, `indexed`, `store_scoped`, `scalar`, or `empty`)

### `.github/actions/multistore-vars-load/action.yml`

Stages the job's variables once (to `$RUNNER_TEMP`, exported as `IAMOTA_STORE_VARS_FILE`) so later `shopify-multistore-resolve-value` steps can apply per-store overrides without each step taking the whole variable set as an input.

Inputs:

- `vars_json` (pass `${{ toJSON(vars) }}`)
- `env_vars_json` (optional; `toJSON(vars)` from a caller job that declares an environment; wins over `vars_json`)

Outputs:

- `file`

### `.github/actions/multistore-resolve-secret/action.yml`

Resolves a secret for a specific store: named (`NAME__STORE_KEY`), then indexed (`NAME_N`), then the scalar/store-keyed `raw` value. The workflow passes the named/indexed candidates, as `secrets[format(...)]`.

Inputs:

- `store` (required)
- `raw`, `raw_named`, `raw_indexed` (optional)

Outputs:

- `value`
- `source`

## Build and Artifact Helpers

### `.github/actions/npm-install/action.yml`

Runs install command when `package.json` exists.

Inputs:

- `working_directory` (optional, default `.`)
- `install_command` (optional, default `npm ci`)
- `if_package_json` (optional `1`/`0`, default `1`)

Outputs:

- `ran`
- `has_package_json`

### `.github/actions/webpack-build/action.yml`

Runs build command when `webpack.config.js` exists.

Inputs:

- `working_directory` (optional, default `.`)
- `build_command` (optional)
- `if_webpack_config` (optional `1`/`0`, default `1`)

Outputs:

- `ran`
- `has_webpack_config`

### `.github/actions/zip-folder/action.yml`

Zips a folder into an archive.

Inputs:

- `folder` (required)
- `output` (required)

### `.github/actions/aws-s3-upload/action.yml`

Uploads file to S3.

Inputs:

- `file` (required)
- `bucket` (required)
- `dest_path` (required)

### `.github/actions/github-artifact-upload/action.yml`

Uploads paths to Actions artifacts.

Inputs:

- `name` (required)
- `path` (required)

## AWS Lambda Helpers

Used by `aws-lambda-deploy.yml`; usable on their own in a custom workflow.

### `.github/actions/aws-lambda-discover/action.yml`

Builds the deploy matrix from `<functions_dir>/*` and resolves the aliases for a branch.

Inputs:

- `functions_dir` (optional, default `functions`)
- `functions` (optional) — space-separated subset; fails if a named folder is missing
- `branch` (required) — `dev` → `dev`; `production`/`prod` → `prod production`; anything else needs `aliases`
- `aliases` (optional) — overrides the branch mapping

Outputs:

- `matrix` — JSON array of `{ "name", "path" }` (`[]` when empty)
- `aliases` — space-separated

### `.github/actions/aws-lambda-package/action.yml`

Copies shared helpers into a function folder, installs its dependencies and zips it into `$RUNNER_TEMP`.

Inputs:

- `function_path` (required)
- `function_name` (required)
- `common_dir` (optional, default `common`)
- `install_command` (optional, default `npm ci --no-audit --no-fund`) — skipped when the folder has no `package.json`; a `package.json` without a committed `package-lock.json` fails

Outputs:

- `zip_file`

### `.github/actions/aws-lambda-publish/action.yml`

Updates an existing function's code, sets its runtime if it differs, publishes a version and creates or moves aliases to it. Expects AWS credentials and region already configured. Writes the alias moves to the run summary.

Inputs:

- `function_name` (required)
- `zip_file` (required)
- `aliases` (required) — space-separated
- `lambda_runtime` (optional) — empty leaves the runtime alone
- `description` (optional) — version description; pass the commit SHA

Outputs:

- `version`

## Repo Checkout Helper

### `.github/actions/iamota-helper-checkout/action.yml`

Checks out helper repository at explicit ref.

Inputs:

- `workflow_ref` (optional fallback for ref extraction)
- `ref` (optional, default `main`)
- `token` (optional; needed for private cross-repo checkout)
- `repository` (optional, default `iamota/iamota-github-actions`)
- `path` (optional, default `.iamota-actions`)

Outputs:

- `ref` (resolved ref)

### `.github/actions/fly-deploy/action.yml`

The steps behind `fly-deploy.yml` and `fly-deploy-github-packages.yml`: checkout (optional `ref`), optional artifact download, optional Docker Hub login, pinned flyctl, Shopify secret staging and `flyctl deploy`. Call one of those workflows rather than this action, so the job runs in the branch's GitHub Environment.

Inputs: the workflows' inputs (`ref`, `config`, `app`, `ha`, `build_args`, `artifact`, `artifact_path`, `remote_only`, `dockerhub_login`, `dockerhub_username`, `flyctl_version`) plus the values the workflows pass from secrets (`fly_api_token`, `shopify_api_key`, `shopify_api_secret`, `dockerhub_token`, `npm_token`).

## Claude Helpers

### `.github/actions/claude-plugins-validate/action.yml`

Validates a Claude plugin marketplace repo for claude.ai organization sync. The file rules come from [`@iamota/claude-plugin-schema`](https://github.com/iamota/iamota-ai-plugins/tree/main/packages/claude-plugin-schema), published from `iamota-ai-plugins` to GitHub Packages; it is the same package kb-web's editors and checks use, so CI and the editor agree. The action installs it, then `validate.mjs` runs every file in the repo (`git ls-files`) through it:

- `SKILL.md` frontmatter limited to the keys claude.ai accepts (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`), a kebab-case `name` matching its folder, description of 1024 characters or fewer
- agents with `name` (no `:`) + `description`, no empty `tools` list, `model` as an alias or `inherit`
- `plugin.json`, `marketplace.json` (names, reserved prefixes, duplicates, `./` sources), `hooks/hooks.json` and `.mcp.json`
- warnings: a description with no "Use when…" trigger, a skill name that doesn't start with a verb, committed `__pycache__`/`.pyc`

and adds the checks that span files:

- marketplace `./` sources that exist, and entry names matching each `plugin.json`
- no top-level `bin/` in any plugin (claude.ai rejects those)
- every `skills/<name>/` folder has a `SKILL.md`
- with `base_ref`: plugins whose files changed must bump their version (compiled Python doesn't count)

Then runs `claude plugin validate --strict` on the marketplace and each plugin.

Inputs:

- `path` (optional, default `.`)
- `base_ref` (optional) — enables the version-bump check; needs full history
- `claude_code_version` (optional, default `latest`)
- `schema_version` (optional, default `0.1.0`) — the `@iamota/claude-plugin-schema` version to install
- `token` (optional, default `github.token`) — passed to npm as `NODE_AUTH_TOKEN` to read the package from GitHub Packages
- `run_claude_validate` (optional `true`/`false`, default `true`)

Permissions: the calling job needs `packages: read` (plus `contents: read`). The package is linked to `iamota-ai-plugins`, so that repo's `GITHUB_TOKEN` can read it; another repo using this action must be granted access under the package's **Manage Actions access**, or pass a `token` with `read:packages`.

Local run: in `iamota-ai-plugins`, `npm ci && npm run build -w @iamota/claude-plugin-schema`, then `node <this repo>/.github/actions/claude-plugins-validate/validate.mjs . [--base origin/main]` (it finds the package in the repo's `node_modules`, or in `CLAUDE_PLUGIN_SCHEMA_DIR`).
