# AGENTS.md

## What this repo is

Bootstrap template for new Django projects — **not** a Django app itself.
`apps/`, `.venv/`, `.env`, `/node_modules` and extra `docker-compose-*.yml`
files are generated and gitignored; never commit them.

`taskfiles/` is a **git submodule** (github.com/koromerzhin/taskfiles).
Change it upstream, not in place. The root `Taskfile.yml` includes it.

## Setup

```sh
# drives everything: STACK, FOLDERSQL/FILESQL, FOLDERLAMPY, SERVERNAME
cp .env.example .env
npm install                 # linters run via npx; cypress, release-it
task --list                 # all tasks (descriptions are in French)
```

## Bootstrap a project

```sh
# runs install.sh in python:3.11.4 Docker: creates .venv,
# installs Django ~=4.0.2, django-admin startproject apps -> apps/,
# freezes apps/requirements.txt
task create:apps

# adds SERVERNAME to ALLOWED_HOSTS in apps/apps/settings.py (sed-based)
task configure
```

`apps/apps/settings.py` and `apps/requirements.txt` only exist after
`task create:apps`.

## Run

```sh
# copysql -> pull -> deploy -> wait -> import SQL -> list services
task exec
task shell                  # shell in the www container
task cmd COMMAND="python manage.py migrate"
```

Launching requires Docker Swarm, the external networks `proxylampy` and
`serverlampy`, Traefik, and a running sibling `lampy` checkout
(`cd lampy && task exec`). `task exec` does **not** start lampy or
MariaDB.

README says `npm run exec`; that script does not exist — use
`task exec`.

## Tests

Only Cypress; it visits `https://$SERVERNAME` loaded from `.env` via
`cypress.config.js`, so a deployed stack is required.

```sh
npx cypress run
```

There is no unit test suite in this repo; Django tests belong to generated
projects (`python manage.py test` inside the container).

## Lint / release

```sh
# yml + md (both skip taskfiles/) + action + docker
task lint:all
```

`lint:action` needs Go (installs `actionlint`); `lint:docker` needs Docker.
CI runs exactly `task lint:all` after `cp .env.example .env`.

Release: `npm run release` (release-it). It requires branch `main` and runs
`task lint:all` first; the default branch here is `develop`, so releases
are cut from `main`.

## Gotchas

- `task copysql` copies `$FOLDERSQL/$FILESQL` to
  `$FOLDERLAMPY/mariadb_init/`; `task exec` then runs lampy's
  `task sql` on that file.
- `install.sh` and `docker-compose-lampy.yml` both use Python 3.11.4;
  Django 4.0.x needs it (Python 3.13 removed `cgi`).
- `database_init/01_django.sql` seeds MariaDB (`django_bdd`, user
  `django`) and is mounted via lampy.
- CI: `.github/workflows/ci.yml` (currently modified locally) has `lint`
  and `launch` jobs on `ubuntu-26.04`; `launch` checks out
  `koromerzhin/lampy` at tag `6.0.0` into `lampy/`, then runs the
  bootstrap/deploy chain above.
