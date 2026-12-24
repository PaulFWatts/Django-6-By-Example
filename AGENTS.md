# AGENTS.md

Fork of Packt's *Django 6 by Example* (`origin`: `PaulFWatts/Django-6-By-Example`, `upstream`: `PacktPublishing/Django-6-By-Example`, default branch `main`).

The repository holds 19 self-contained chapter snapshots (`Chapter01`–`Chapter19`) across 5 Django projects. Keep edits scoped to the active chapter unless explicitly asked to propagate changes across chapters. Never commit `.env`, `db.sqlite3`, `data/`, or media uploads (all gitignored, except `Chapter17/myagent/shop/data/`).

## Chapter-to-Project Map

| Chapters | Project Dir | App / Notes |
| --- | --- | --- |
| `Chapter01`–`Chapter03` | `mysite` | Blog — SQLite in Ch01–02; PostgreSQL, `django-taggit`, `markdown` in Ch03 |
| `Chapter04`–`Chapter07` | `bookmarks` | Social site — auth, Google OAuth2 in Ch05–07, `easy-thumbnails` in Ch06–07, Redis + `django-debug-toolbar` in Ch07 |
| `Chapter08`–`Chapter11` | `myshop` | Online shop — Celery/Flower, Stripe + WeasyPrint in Ch09–11, Redis + coupons in Ch10–11, HTMX + i18n/Rosetta/Parler/localflavor in Ch11 |
| `Chapter12`–`Chapter16`, `Chapter18`–`Chapter19` | `educa` | E-learning — CMS, Redis/Memcached + `django-redisboard` in Ch14+, DRF API in Ch15+, `pytest`/`pytest-django` in Ch16/18/19, Channels/Daphne WebSocket chat in Ch18+, Nginx/uWSGI/PostgreSQL/split settings in Ch19 |
| `Chapter17` | `myagent` | AI agent — Leaf & Kettle tea shop chat using `django-htmx` + `google-genai` |

## Python Tooling (`uv` + `ruff`)

- Always use `uv` (`uv sync`, `uv run`, `uv add`) and `ruff` (`ruff check`, `ruff format`); never bare `pip`, `venv`, `flake8`, `black`, or `isort`.
- Chapters require Python `>=3.12` (Dockerfiles pin `python:3.12.3`). On hosts with a newer default Python (e.g., Python 3.15 on this Windows machine), pass `--python 3.12` (e.g., `uv sync --python 3.12`) if pinned dependencies fail to resolve or build.
- Standard local workflow from `ChapterXX/`:

  ```powershell
  cd ChapterXX
  uv sync
  cd <project_dir>
  uv run python manage.py migrate
  uv run python manage.py check
  uv run python manage.py runserver
  ```

- Dockerfiles install from `requirements.txt`. When updating dependencies in a Docker-enabled chapter, keep `pyproject.toml`, `uv.lock`, and `requirements.txt` in sync.
- **`Chapter05` exception:** contains only `requirements.txt` (no `pyproject.toml` or `uv.lock`). Use `uv venv` + `uv pip install -r requirements.txt` unless migrating it to `pyproject.toml`.

## Testing, Fixtures & Formatting

- There is no repo-level CI, build, or test runner. Verify inside the active chapter's Django project directory with `uv run python manage.py check` (and `uv run python manage.py migrate --check` when touching models or migrations).
- **Tests:**
  - `Chapter16`, `Chapter18`, and `Chapter19` include real `pytest` / `pytest-django` suites (`pytest.ini`, `conftest.py`, `courses/tests/`, `students/tests/`). Run `uv run pytest` from `<Chapter>/educa/` (in `Chapter19`, pass `--ds=educa.settings.local`).
  - Earlier chapters only contain stub `tests.py` files; run `uv run python manage.py test` after adding tests.
- **Fixtures:**
  - `Chapter01`–`Chapter03`: `fixtures/chapter_1.json` .. `chapter_3.json` (apply migrations and create superuser `admin` first, then run `uv run python manage.py loaddata fixtures/chapter_<n>.json`).
  - `Chapter10`–`Chapter11`: `shop/fixtures/products.json`.
  - `Chapter12`–`Chapter16`, `Chapter18`–`Chapter19`: `courses/fixtures/subjects.json`.
  - `Chapter17`: `shop/data/products.json` (loaded directly by catalog code, not via `loaddata`).
- **Style & formatting:** follow `.editorconfig` (UTF-8, LF, 4-space `.py` with 79-char max line length, 2-space `.html`/`.css`/`.js`/`.json`/`.md`/`.toml`/`.yml`/`.yaml`). Chapters `04`, `09`–`11`, and `19` configure `[tool.ruff.format] quote-style = "single"`. Scope `ruff check` and `ruff format` to touched files only.

## Docker Compose & Operational Gotchas

- **Not all chapters have Docker files:** unlike what `README.md` states, `Chapter05`, `Chapter09`, `Chapter10`, `Chapter11`, and `Chapter17` have no `Dockerfile`, `docker-compose.yml`, or `do.sh`. `Chapter19` has `Dockerfile` and `docker-compose.yml` but no `do.sh`.
- **`do.sh` caveats:** it is a Bash script relying on `tput` (run in Git Bash/WSL, or call `docker compose` directly from PowerShell). Upstream path bugs:
  - `Chapter01/do.sh` hardcodes `-w /code/educa` (project dir is `mysite`).
  - `Chapter04/do.sh` hardcodes `-w /code/mysite` (project dir is `bookmarks`).
  - These break `shell`, `migrate`, `makemigrations`, and `check` unless fixed or bypassed with `docker compose exec -w /code/<project_dir> web_run ...`.
- **`Chapter19` split settings & Windows caveat:**
  - `educa/settings/` (`base.py`, `local.py`, `prod.py`) shadows `educa/settings.py`, while `manage.py` and `pytest.ini` still default `DJANGO_SETTINGS_MODULE` to `educa.settings` (empty `__init__.py`).
  - Always pass `--settings=educa.settings.local` (or set `DJANGO_SETTINGS_MODULE=educa.settings.local`) locally, and set `DJANGO_SETTINGS_MODULE=educa.settings.prod` in `.env` for Docker.
  - `uwsgi` does not build natively on Windows — run Chapter 19 via Docker Compose or skip `uwsgi` for local dev.
- **Required `.env` files (`python-decouple`):** the following chapters read env vars at settings import time:
  - `Chapter02`–`Chapter03`: email and PostgreSQL (`Chapter03` has no `.env.example` — adapt `Chapter02/.env.example`).
  - `Chapter05`–`Chapter07`: `GOOGLE_OAUTH2_KEY`, `GOOGLE_OAUTH2_SECRET`.
  - `Chapter09`–`Chapter11`: `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.
  - `Chapter17`: `DJANGO_SECRET_KEY`, `GEMINI_API_KEY`, `GEMINI_MODEL`.
  - `Chapter19`: `DJANGO_SETTINGS_MODULE`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`.
- **External services:**
  - **PostgreSQL:** `Chapter03` and `Chapter19`.
  - **Redis:** `Chapter07`, `Chapter10`–`Chapter11`, `Chapter14`–`Chapter16`, `Chapter18`–`Chapter19`. In `Chapter07`, `Chapter14`–`Chapter16`, and `Chapter18`, `settings.py` defaults to `localhost`/`127.0.0.1:6379` — switch to `cache:6379` when running under Docker Compose.
  - **Celery / WeasyPrint:** `Chapter08` sets `CELERY_TASK_ALWAYS_EAGER = True`. `Chapter09`–`Chapter11` use Celery and WeasyPrint (WeasyPrint requires native Pango/GTK libraries on Windows).
