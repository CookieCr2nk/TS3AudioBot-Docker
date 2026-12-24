# AGENTS.md

Read this file before changing anything in this repository. If the change is under `panel/`, read `panel/AGENTS.md` next. For panel code, the panel file wins when the two disagree.

`README.md` is the human guide. This file is the rules for edits. Do not copy the README into comments or into new Markdown files.

## Language

Write everything in English. That includes docs, commit messages, code, comments, UI source strings, SQL comments, and Compose comments. English is the source language and has no catalog. Each translation is `panel/src/locales/<id>.js`. Register it in `languages` and `catalogs` in `panel/src/i18n.js`. Add a catalog only when the user asks for that language. Do not put translated text into views, routes, or error messages. Those stay English keys, and the catalog maps them. The panel offers Automatic plus every registered language. The cookie `ts3panel-lang` stores `auto` or a language id.

## What this repo is

Docker image for [TS3AudioBot](https://github.com/Splamy/TS3AudioBot) and an optional web panel. Remote is `https://github.com/CookieCr2nk/TS3AudioBot-Docker`.

`main` is the default branch. `develop` is the other long-lived branch. A push to `main` publishes the GHCR tag `:main`. A push to `develop` publishes `:develop`. A `v*.*.*` tag publishes `:<version>` and `:<major>.<minor>`. Compose reads `IMAGE_TAG` and defaults to `main`. Do not hardcode `:main` or `:develop` in the Compose files. `BOT_REF` is a git ref of Splamy/TS3AudioBot. The default is `develop`.

Three Compose files. Each one is a complete stack and starts on its own:

| File | Contents |
|---|---|
| `docker-compose.yml` | bot only |
| `docker-compose.panel.yml` | bot, panel, MariaDB 11.4 |
| `docker-compose.panel-external-db.yml` | bot, panel, external MariaDB |

Images: `ghcr.io/cookiecr2nk/ts3audiobot-docker:${IMAGE_TAG:-main}` and `ghcr.io/cookiecr2nk/ts3audiobot-docker-panel:${IMAGE_TAG:-main}`. After a publish, the workflow deletes older GHCR versions. It keeps `main`, `develop`, `master`, release tags, the three newest `sha-` tags, and the untagged platform manifests those kept images reference.

## Bot image

The bot is built in the image from the latest `develop` commit of Splamy/TS3AudioBot. CI resolves that commit with `git ls-remote` and passes it as `BOT_COMMIT`, so a new upstream commit rebuilds the clone layer. `CACHE_WEEK` refreshes yt-dlp each ISO week. Upstream does not publish that build. The README command is `dotnet build --framework net10.0 --configuration Release TS3AudioBot`, and the process is `dotnet TS3AudioBot.dll`. Do not break these limits:

- `/tmp` is a tmpfs of 256 MiB with `exec`. The root filesystem is read-only, so temporary files go there.
- The runtime stage is `mcr.microsoft.com/dotnet/runtime:10.0` (Ubuntu 24.04). The builder is `mcr.microsoft.com/dotnet/sdk:10.0`. Do not set invariant globalization. Do not go back to the 0.12 single-file tarball. That binary is .NET Core 3.1 and exits when it cannot load the host ICU.
- The image needs a `libopus.so` link to `libopus.so.0`.
- The process runs as `ts3audiobot` (UID 9999), with a read-only root filesystem and no Linux capabilities.
- `yt-dlp` is a self-contained binary per architecture. `linux/arm/v7` uses `yt-dlp_linux_armv7l.zip` and keeps its `_internal` directory next to the binary. Download it in the builder and do not execute it there. The builder is the host architecture, so an arm64 binary fails with `ld-linux-aarch64.so.1` missing. The bot image is published for `linux/amd64`, `linux/arm64`, and `linux/arm/v7`. The panel image stays `linux/amd64` and `linux/arm64`.

## Config and runtime data

`config/` is the seed. The image copies it to `/data`. Compose mounts the named volume `ts3audiobot-data` there. Docker fills that volume from the image only while the volume is empty. After that, only the volume counts. `make init-data` still copies `config/` to the gitignored host directory `data/` and does not change the volume.

The TeamSpeak address, name, and identity live in `/data/bots/<name>/bot.toml` on that volume. The identity stays a file. The panel does not write it.

## Network and rights

Port 58913 is not published on the host. In the panel setup only the bot and the panel share the `botapi` network. MariaDB is on `paneldb` and cannot see the bot API.

`config/rights.toml` sets `isapi = true` on the admin rule, so every API caller is an admin. That stays safe only while 58913 is not published. Do not remove that line and do not map the port unless the user asks for it and the rights are tightened first.

An API token in the panel is required only when the bot sits outside this network. On the Compose network leave the UID and token empty.

## Panel hosting

`panel/AGENTS.md` is the map of panel pages, rights, API groups, and client rules. One Docker container is one panel instance. One instance can hold several TeamSpeak bots. The panel does not create containers. An administrator registers the API address and can set an owner. The owner can create bots on that instance. The account a bot is assigned to can delete that bot. Other accounts get control through grants. An assigned bot stays visible only while the account owns that instance or holds a grant on it, and the grant's control flag decides whether the account may act on it. A user account must be assigned to at least one instance, so an administrator without one cannot be demoted to user. Accounts other than administrators see only bots assigned to them. They can create bots only when `users.can_create_bots` is on. Otherwise an administrator assigns bots to them from Bots. `users.bot_limit` caps how many bots count for that account: the assignee, or the instance owner when nobody is assigned. NULL means unlimited. An instance with no owner has no limit. A suspended account cannot sign in. There is no billing and no ticket system. Passwords are not stored in the panel database. A new account may be created with no password and cannot sign in until one is set. An administrator can also create invite tokens. A token registers one user account with the instances, bot permission, and bot limit chosen for it.

## Checks

- `make test` checks the config and the Compose and workflow YAML, and runs the panel tests and the GHCR prune test when `node` is on `PATH`.
- `make panel-test` is the panel tests only.
- `npm run build` in `panel/` builds the client. Run it after a change under `panel/client/`. The tests do not compile JSX.
- A checkout can have no `node`, no `docker`, or no MariaDB. A missing binary is not a passing test. Say which check did not run. Panel tests are described in `panel/AGENTS.md`.

## Agent setup

`CLAUDE.md`, `.cursor/rules/project.mdc`, and `.grok/rules/start.md` only point to this file. Put rules here or in `panel/AGENTS.md`, not in those files.

`.claude/settings.json` holds shared Claude Code settings (model choices). It holds no rules. Other files under `.claude/` stay ignored.

Check `node -v` first. The panel image and CI run Node 26 (`engines` in `panel/package.json`). Some agent containers have Node 22 first on `PATH`, and sometimes also on `/usr/local/bin`. The panel tests pass on Node 22, so a Node 22 result counts as a test run, but say which version ran. Install dependencies with `npm ci --ignore-scripts` from `panel/`.

When MariaDB is available, start it with `mysqld` and the socket `/run/mysqld/mysqld.sock`, because `systemd` is not running and `policy-rc.d` blocks `service`. Let it listen on `127.0.0.1:3307`. Port 3306 stays closed so `make test` still reports a refused database connection. Do not export `DB_PORT` into the shell that runs `make test`. When `mysqld` is missing, skip the live run and say so.

The database is `ts3panel`. The user and password are both `ts3panel`. The panel process uses `DB_HOST=127.0.0.1`, `DB_PORT=3307`, `TOKEN_KEY=dev-only-token-key`, `ADMIN_USER=admin`, and `ADMIN_PASSWORD=dev-admin-password`. `npm start` in `panel/` serves the API on port 8080. `npm run client -- --host 127.0.0.1 --port 5173` serves the UI, and that dev server proxies `/api` to 8080. Sign in at `http://127.0.0.1:5173` as `admin` / `dev-admin-password`.

The bot image is not built in agent containers. An instance can be saved without a bot process; Overview then shows that API address as unreachable.

## Before you finish

1. `make test` passes, or you said which part could not run.
2. After a client change, `npm run build` in `panel/` passes.
3. Every new UI string or fixed error sentence is in every catalog, and a removed string is gone from every catalog. The catalog test fails on both.
4. A behavior change has a test in `panel/test/` and, when users can see it, a line in `CHANGELOG.md` under `[Unreleased]`.
5. `README.md`, this file, and `panel/AGENTS.md` still describe the code. Fix the file that is wrong instead of adding a new one.

## Commits

Do not commit and do not push unless the user asks.

Commit subjects match the existing ones: `feat:`, `fix:`, or `chore:`, English, lowercase after the colon. Update `CHANGELOG.md` under `[Unreleased]` when user-visible behavior changes.
