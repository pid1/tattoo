# tattoo — agent guide

Daily feed digest: polls RSS/Atom and YouTube feeds, acquires full content, runs a two-pass LLM usefulness gate, and publishes a static briefing plus a Pushover digest. Sibling of `pid1/reveille` (pipeline conventions), `pid1/rally` (settings layer), and `pid1/puffin` (operational hygiene). The full design lives outside this repo; this file covers what you need to work here.

## Commands

All operations are devenv scripts. **Always use these — run `lint`, not `ruff check .`; run `test`, not `uv run pytest`.**

| Command                                              | What it does                                          | Blocking |
| ---------------------------------------------------- | ----------------------------------------------------- | -------- |
| `setup`                                              | Initialize repo (install deps)                        | No       |
| `dev`                                                | FastAPI dev server on port 8000                       | **Yes**  |
| `dev-start` / `dev-stop` / `dev-status` / `dev-logs` | Background dev server quartet                         | No       |
| `lint` / `lint-fix` / `format`                       | ruff                                                  | No       |
| `test`                                               | pytest                                                | No       |
| `check`                                              | lint + format check + tests — run before pushing      | No       |
| `run-once`                                           | Init the db and run the pipeline once                 | No       |
| `add-source`                                         | Add a source row (`add-source web <feed_url> <name>`) | No       |
| `backup`                                             | Snapshot the database                                 | No       |

Without devenv: `uv sync`, then `PYTHONPATH=src uv run pytest` etc. Never bare `python` or `pip`.

## For AI agents

1. Always use devenv scripts (table above).
2. Prefer the background dev-server commands; check `dev-status` before starting, `dev-logs` after.
3. Never destructively mutate a local dev database — the pytest harness gives every test an isolated tmp database; use it.
4. Run `check` before pushing.

## Architecture facts you would otherwise get wrong

- **src layout, never installed.** `src/` is put on `PYTHONPATH` (pytest ini, devenv env, Dockerfile). There is no build backend and no console entry point; the server is `uvicorn tattoo.main:app`, one-shots are `python -m tattoo.pipeline` / `python -m tattoo.backup`.
- **`templates/`, `static/`, and `migrations/` live at the repo root**, outside the package, and are copied separately in the Dockerfile.
- **Stdlib `sqlite3`, no ORM, no Alembic.** Migrations are numbered files in `migrations/`, each exporting an idempotent `migrate() -> bool`, ordered by the hand-maintained list in `migrations/run_migrations.py`. They must be idempotent by introspection (no version table), additive, standalone-runnable, and tested by running twice. Migration 001 creates the schema and must not early-return on a missing db file; later migrations should.
- **Startup sequence** (`database.init_db()`): ensure dirs → pre-migration backup → run migrations. Every connection gets `PRAGMA foreign_keys=ON` — sqlite defaults it off and `ON DELETE CASCADE` is inert without it.
- **All outbound HTTP goes through `sources/base.py`** (stdlib `urllib.request`; errors normalized to `RuntimeError` with the shape `HTTP {code} from {url}: ...`). Tests mock at this seam. Do not add `httpx`/`requests`; the only sanctioned parsing/extraction deps are `feedparser` and (from M2) `trafilatura`.
- **Configuration is authoritative in the SQLite `settings` table** (string key/value). Env vars only override paths and secrets (`TATTOO_DB_PATH`, `TATTOO_DIST_PATH`, `TATTOO_BACKUP_KEEP`, `ANTHROPIC_API_KEY`, `PUSHOVER_API_KEY`, `PUSHOVER_USER_KEY`, `YOUTUBE_API_KEY`). Secret env overrides win over the db and are never written back.
- **The scheduler is an in-process daemon thread** (`scheduler.py`), started from the FastAPI lifespan. It re-reads its schedule from the db each cycle and persists `last_run_date` in settings. Tests never start it: the `client` fixture deliberately skips lifespan.
- **Ingest is bounded twice.** `sources.daily_item_cap` meters items per local day, and `sources.backfill_cutoff` bounds history: a source's _first_ poll takes only its newest `pipeline.FIRST_RUN_ITEM_LIMIT` entries and stamps the cutoff at the oldest of them; every later poll ignores anything published before it. Without the cutoff the daily cap does not stop a back catalogue, it just meters it in over weeks. A NULL cutoff means "first poll has not happened yet", so an empty first poll stays a first poll.
- **A source failure is data, not an exception.** The pipeline only records `status='failed'`; nothing propagates. The notifier never raises. Errors render on the page rather than being hidden.
- **Logs are structured JSON on stdout** via `tattoo.log.log(subsystem, msg, **fields)` — no `logging` module. Every skip path logs a reason. No healthcheck endpoint or heartbeat exists, by decision: logs are the observability surface.
- **Rendered pages are static files** written to the dist volume; the app serves them via `StaticFiles` mounts with `Cache-Control: no-cache` (stable URLs, daily-changing bytes). The dashboard page is a byte-identical plain copy of the dated archive page — never a symlink. Briefing pages inline their CSS to stay self-contained; `static/styles.css` styles `/settings` only.
- **LLM calls go through `judge.call_llm`** — raw Anthropic Messages API over `sources/base.post_json`, no SDK. Static instructions in the `system` block with ephemeral `cache_control`; text read as a type-filtered join over content blocks; JSON parsed with a balanced-object fallback. Token usage feeds `runs.token_usage` plus per-row columns on `judgments`/`extractions` — reporting only. **No token limits, by design**: no run budget, no configurable output cap; every call sends `max_tokens = model_max_output(conn, model)`, from `MODEL_LIMITS` or, for a model missing there, the Models API (`GET /v1/models/{id}`, cached per process; a failed lookup raises rather than guessing a small cap). Content is still clipped to the context window (`model_max_content_chars`) and a `max_tokens` stop still raises `TruncatedResponse`.
- **Prompts are versioned, not files at runtime.** `prompts/*.md` only seeds `prompt_history` on first run; after that the DB is authoritative (pointer keys `current_{name}_history_id` in settings). Save = insert + repoint; rollback = repoint only, never insert. Every judgment/extraction records its `prompt_history_id`.
- **Secrets are write-only through the API.** `GET /api/settings` returns `{set, hint, env_override}` metadata, never the value; blank on PUT means keep. Do not add any endpoint that returns a stored secret.
- **Shadow mode** (`shadow_mode` setting, default `"true"`) renders every item with its score and rejection reason; flipping it off makes rejections invisible. Suppression happens in `pipeline._sections_for_today`, nowhere else.

## Style

- Python 3.15, PEP-604 unions, `from __future__ import annotations`.
- Lowercase docstrings and comments; comments record _why_ (and the evidence), not what.
- Tests are plain pytest functions; docstrings state the rule being locked in.

## Sadr

### Build and test
- `uv sync --locked`, then `uv run pytest` (173 passed), `uv run ruff check .` and `uv run ruff format --check .`. These match the `check` devenv script and the steps in `.github/workflows/tests.yml`.
- To run the app, `docker build -t tattoo .`, then `docker run --network none tattoo` and request routes inside the container. `/settings` and `/api/settings` answer 200. `/` redirects to `/dashboard/`, which answers 404 until the first briefing renders. A fresh database has no sources, so the scheduler fetches nothing.
- Set `https://devenv.cachix.org` as a trusted substituter in `/etc/nix/nix.conf` after you install Nix and before you install devenv, then restart nix-daemon. The Nix 2.36.0 multi-user installer overwrites an existing `/etc/nix/nix.conf`. With the substituter, `nix profile add github:cachix/devenv/v2.4.0` fetched devenv from the cache in about 1 minute on 2026-12-13, under Nix 2.36.0.
- `devenv shell` writes an untracked `.pre-commit-config.yaml` at the repo root and a prek `pre-commit` hook in the clone's `.git/hooks`. Delete both before committing, or `git commit` fails because the config file is missing.
- The devenv shell sets `UV_PYTHON_DOWNLOADS=never`, so `uv sync` there fails with "No interpreter found" when `.python-version` names a Python patch that the locked nixpkgs does not ship.

### Toolchain
- uv with a committed `uv.lock`. `pyproject.toml` sets the uv cooldown, `[tool.uv] exclude-newer = "7 days"`. Sadr puts its per-package caps in `[tool.uv.exclude-newer-package]`, and the table is absent while there are no caps.
- Python 3.15.2 in `.python-version` and `>=3.15` in `pyproject.toml`. `devenv.nix` takes `pkgs.python315` from nixpkgs-unstable, and the first channel release that ships 3.15.3 is c6886d4 (2026-12-25). So `.python-version` holds at 3.15.2 with a `# sadr: hold` comment until c6886d4 clears the cooldown at 2027-01-01T07:01Z, and the Dockerfile uses python:3.15.3-slim. uv skips `#` comment lines in `.python-version`.
- The repo commits `devenv.lock`, which pins the devenv inputs `nixpkgs`, `devenv` and `git-hooks`. Move each one only to a commit or channel release at least 7 days old.
- `devenv update NAME` moves one devenv.lock input to its newest commit. To move nixpkgs to a nixpkgs-unstable channel release at least 7 days old, edit devenv.lock by hand. Take the rev from `https://releases.nixos.org/nixpkgs/<release>/git-revision`. Take its `narHash` and `lastModified` from `nix flake prefetch github:NixOS/nixpkgs/<rev> --json`.

### Deploys outside CI
- The Dockerfile installs with `uv sync --no-dev --frozen`, so production installs come from `uv.lock`. `.github/workflows/container.yml` builds the image.

### Security notes
- feedparser parses untrusted feeds with `xml.sax.expatreader.ExpatParser`. In the python:*-slim image, pyexpat links CPython's bundled libexpat, not a system one. So a CPython release that updates its bundled libexpat is a security fix for this app.
