# tool-github-export

> **TL;DR** — everything lives at `https://data.devartslab.com`:
>
> | You want                 | URL                                      |
> | ------------------------ | ---------------------------------------- |
> | Browse repos (FTP-style) | `data.devartslab.com`                    |
> | JSON API                 | `data.devartslab.com/v1/repos`           |
> | Private data             | same URLs + password `PRIVATE_API_TOKEN` |

Export GitHub repository metadata from multiple owners (orgs + users) into versioned JSON artifacts that any project can consume over HTTP.

This repo is the single source of truth for "which repos exist, what are they, and how should they be categorized" across DevArts Lab properties: the devartslab.com directory, portfolio components, the resume builder, and anything else that needs a project list.

## How it works

```
export.config.yaml  -->  github-export (GraphQL v4)  -->  data/repos.public.json   (committed here, public)
                        |                          -->  data/repos.private.json  (pushed to a private repo)
                        v
              categories | overrides | filters

GitHub Action (daily) writes the files; the data.devartslab.com Worker
pulls them into R2 on a daily cron and serves a filtered JSON API on top.
```

A scheduled GitHub Action runs the exporter daily at 06:13 UTC (or on demand via `workflow_dispatch`), validates the output against the JSON schema, and commits `data/repos.public.json` back to this repo. The Worker syncs R2 from the committed files daily at 07:00 UTC; `POST /v1/admin/sync` remains available to force an immediate refresh. `repos.private.json` is pushed to a separate private repo (see [Private output](#private-output)).

## Outputs

| File                 | Visibility                                     | Where it goes                                                        |
| -------------------- | ---------------------------------------------- | -------------------------------------------------------------------- |
| `repos.public.json`  | public repos only, minus `exclude` overrides   | committed to `data/` in this repo                                    |
| `repos.private.json` | all repos the token can see (public + private) | pushed to the private repo named by the `PRIVATE_DATA_REPO` variable |

### Consumer URLs (public export)

| Endpoint     | URL                                                                                              | Notes                                                                |
| ------------ | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| **API**      | `https://data.devartslab.com`                                                                    | Cloudflare Worker + R2, filtered endpoints, ~1 day freshness         |
| raw          | `https://raw.githubusercontent.com/DevArtsLab/tool-github-export/main/data/repos.public.json`    | always fresh, rate-limited lightly                                   |
| jsDelivr CDN | `https://cdn.jsdelivr.net/gh/DevArtsLab/tool-github-export@main/data/repos.public.json`          | cached, fast, CORS-friendly; pin `@<commit>` for deterministic reads |
| schema       | `https://raw.githubusercontent.com/DevArtsLab/tool-github-export/main/schemas/repos.schema.json` | JSON Schema 2020-12                                                  |

### Consuming it

```bash
# curl
curl -s https://cdn.jsdelivr.net/gh/DevArtsLab/tool-github-export@main/data/repos.public.json
```

```ts
// TypeScript / frontend
const res = await fetch(
  "https://cdn.jsdelivr.net/gh/DevArtsLab/tool-github-export@main/data/repos.public.json",
);
const { repositories, stats, generated_at } = await res.json();
const tools = repositories.filter((r) => r.category === "tool");
```

```python
# Python
import httpx
data = httpx.get(
    "https://cdn.jsdelivr.net/gh/DevArtsLab/tool-github-export@main/data/repos.public.json"
).json()
```

See `examples/consumer.html` for a working browser page (serve it with `uv run python -m http.server`).

## API: data.devartslab.com

The `worker/` directory is a Cloudflare Worker serving both exports from R2 at `https://data.devartslab.com`. It syncs from GitHub once a day (cron, 07:00 UTC, after the export workflow commits) since Bot Fight Mode challenges non-browser clients from CI. `POST /v1/admin/sync` accepts manual calls to force a refresh.

| Endpoint                       | Description                  |
| ------------------------------ | ---------------------------- |
| `GET /`                        | FTP-style browse root        |
| `GET /v1`                      | JSON index + endpoint docs   |
| `GET /health`                  | liveness + R2 dataset status |
| `GET /v1/repos`                | filtered list (params below) |
| `GET /v1/repos/{owner}/{name}` | single repository            |
| `GET /v1/stats`                | export stats block           |
| `GET /v1/categories`           | repo count per category      |
| `GET /v1/tags`                 | repo count per tag           |
| `GET /v1/languages`            | repo count per language      |
| `GET /v1/export.json`          | the whole export document    |
| `GET /browse`                  | FTP-style directory index    |

`/v1/repos` query params: `category`, `owner`, `tag`, `lang`, `featured`, `q` (free text), `sort` (pushed_at/stars/forks/name/created_at/updated_at/size_kb/open_issues), `order` (asc/desc), `limit`, `offset`.

```bash
curl -s "https://data.devartslab.com/v1/repos?category=tool&sort=stars&order=desc"
curl -s "https://data.devartslab.com/v1/repos/DevArtsLab/tool-github-export"
```

**Private dataset:** any `GET /v1/*` endpoint served with `Authorization: Bearer $PRIVATE_API_TOKEN` returns the private export instead (superset of the public one). On the private dataset, `visibility=private` is honored as an extra filter. Authed responses are never cached.

**FTP-style browse:** `https://data.devartslab.com/browse/` renders a human-readable directory listing: `/browse/{public,private}/<owner>/<repo>/` with `../` navigation, columns for category/language/stars/last-push/size, and a field listing + `repo.json` link on each repo page. `/browse/private/` challenges with HTTP Basic auth (browsers show the classic login dialog; any username, password = `$PRIVATE_API_TOKEN`). Private browse responses are `no-store`.

### Worker ops

```bash
cd worker
npm install
npx wrangler deploy                    # deploys + attaches data.devartslab.com
npx wrangler secret put GH_EXPORT_TOKEN     # fine-grained PAT, contents:read on the data repo only
npx wrangler secret put PRIVATE_API_TOKEN   # consumer bearer for private dataset
```

Local dev: `npx wrangler dev` serves on `localhost:8787` with a simulated (empty) R2 — put both secrets in `worker/.dev.vars` (gitignored), then `curl -X POST localhost:8787/v1/admin/sync -H "Authorization: Bearer $PRIVATE_API_TOKEN"` once to pull the datasets. Edit `src/index.ts`, wrangler hot-reloads.

CI deploys are intentionally not wired yet (needs a scoped Cloudflare API token; the wrangler OAuth token expires and should not be stored in repo secrets).

## The contract

Top-level fields: `schema_version`, `generated_at`, `generator`, `sources`, `stats` (incl. `by_category`), `repositories[]`.

Each repository carries: identity (`name`, `full_name`, `owner`, `owner_type`, `display_name`), links (`url`, `homepage`, `image_url`), classification (`category`, `tags`, `featured`, `visibility`), code (`primary_language`, `languages[]` with byte percentages, `license`, `default_branch`, `size_kb`), activity (`created_at`, `updated_at`, `pushed_at`, `latest_release`), stats (`stars`, `forks`, `watchers`, `open_issues`), and flags (`is_fork`, `is_archived`, `is_template`, `forked_from`).

**`category` is the stable filter field.** It is derived from the repo name prefix via `categories` in `export.config.yaml` (`tool-` -> `tool`, `devarts-`/`devartslab-` -> `org-infra`, everything else -> `project`). Consumers should filter on `category`, not parse names. `tags` remains the freeform field (GitHub topics + override tags).

**Versioning:** `schema_version` follows semver. Additive fields bump the minor version; renames/removals bump the major version and are announced in release notes.

## Configuration (`export.config.yaml`)

```yaml
sources: # owners to scan: {type: user|organization, login: ..., token_env: ENV_VAR?}
filters: # include_forks / include_archived / include_templates
categories: # "prefix-": category  (first match wins, case-insensitive)
default_category: project
outputs: # dir + filenames
overrides: # per-repo, keyed by "owner/repo"
```

Per-repo `overrides`:

```yaml
overrides:
  "DevArtsLab/tool-github-export":
    display_name: "GitHub Export" # pretty name for directories/resumes
    description: "..." # replaces the GitHub description
    category: tool # overrides prefix-derived category
    featured: true # consumers can surface this
    tags_add: ["cli"] # merged into tags
    exclude: true # kept out of repos.public.json only
```

## Running it

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run github-export export                 # writes data/repos.{public,private}.json
uv run github-export export --public-only   # public artifact only
uv run github-export validate data/repos.public.json
uv run github-export schema > my-schema.json
uv run pytest                               # tests
uv run ruff check .                         # lint
```

Token resolution order: `--token` flag -> `GH_EXPORT_TOKEN` / `GH_TOKEN` / `GITHUB_TOKEN` env -> `gh auth token` fallback. A source can set `token_env` to name an env var holding a dedicated token for that owner; this is how each source uses a fine-grained PAT scoped to its own resource owner.

## GitHub Action

`.github/workflows/export.yml` runs daily + on demand:

1. `github-export export` writes `data/repos.public.json` + `data/repos.private.json`
2. both files are validated against `schemas/repos.schema.json`
3. `repos.public.json` is published as a PR by the DevArtsLab PR Automation app and squash-merged automatically
4. `repos.private.json` is pushed to the private data repo (if configured)

### PR automation

Ordered chain for every change to this repo:

1. `auto-pr.yml`: a feature-branch push opens a PR.
2. `ci.yml`: the required `test` check runs on every PR.
3. `auto-merge-on-approve.yml`: an approval from a `TRUSTED_APPROVERS` login squash-merges the PR and deletes the branch.
4. `export.yml` data PRs skip the approval gate: the app is a ruleset bypass actor, so data merges stay fully automatic.
5. Local side: `git sync` switches to the default branch and pulls; `git sweep` asks before deleting each stale branch.

Ruleset `default-branch-protection`: PR required, 1 approval, `test` check required. Bypass actors (pull_request scope only): the automation app and the repo owner.

### Required secrets / variables

| Name                   | Kind     | Value                                                                                                                                                             |
| ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GH_EXPORT_TOKEN`      | secret   | Fine-grained PAT, resource owner `DevArtsLab`, all repositories, Contents: read & write + Issues: read (read for the export, write to push `repos.private.json`). |
| `GH_EXPORT_USER_TOKEN` | secret   | Fine-grained PAT, resource owner `AmirhosseinOlyaei`, all repositories, Contents: read-only + Issues: read. Feeds the `token_env` source in `export.config.yaml`. |
| `PRIVATE_DATA_REPO`    | variable | e.g. `DevArtsLab/tool-github-export-data`. If unset, the private file is generated and validated but not published.                                               |
| `LAB_AUTOMATION_APP_ID` | variable | App ID of the `devartslab-pr-automation` GitHub App. |
| `LAB_AUTOMATION_PRIVATE_KEY` | secret | Private key for the app; mints per-run tokens for PR create/merge. |
| `TRUSTED_APPROVERS` | variable | JSON array of logins whose approval triggers auto-merge. |

Fine-grained PATs are scoped to a single resource owner, which is why the user source needs its own token. The `GITHUB_TOKEN` provided by Actions cannot be used here: it is scoped to this repository and cannot list org/user repositories.

## Private output

Private repos and repos marked `exclude: true` never reach `repos.public.json`. The private export is pushed to a separate **private** repo so it can be consumed by trusted consumers (e.g. the resume builder) via the GitHub API with a token, without exposing private repo names publicly.

## Roadmap

- Optional AI enrichment block (`ai` field per repo: summary, tech stack, highlights) via a model API in the Action
- CI deploy for `worker/` on merge (needs a scoped Cloudflare API token)
- `repos.featured.json` convenience view

## License

MIT
