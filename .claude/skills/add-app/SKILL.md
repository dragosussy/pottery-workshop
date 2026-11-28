---
name: add-app
description: Add a new app to atelier. Scaffolds apps/<name>/ and wires it into docker-compose, the gateway, the homepage, deploy.sh, the root Makefile and the docs. Use when the human asks for a new app or service on the Pi.
---

# Add an app

## Before writing anything

Agree these with the human:

- **The problem**, and why it can't be a feature of an existing app.
- **The name.** It becomes the URL (`/<name>/`), the data folder
  (`data/<name>/`), the compose service and the image, so changing it later
  means moving data on the Pi.
- **Hardware.** Only humidity has device access. An app that needs hardware
  needs a simulated version for development.
- **Own code or off-the-shelf.** Off-the-shelf software is allowed if it can
  follow the rules.

## The rules

The app must follow every one of the
[rules every app follows](../../../docs/architecture.md#rules-every-app-follows).
Read them first. The numbered steps in
[Adding an app](../../../docs/architecture.md#adding-an-app) are the source of
truth. What follows is the file-by-file detail.

## Start from glaze

Glaze is the app without hardware. Copy its shape, not its features:

- `cmd/<name>/`: the binary.
- `internal/app/`: the HTTP handlers and their `http_test.go`, and the
  database.
- `web/`: Vue and Vite with `base: '/<name>/'`, embedded through `embed.go`
  (`embed_stub.go` lets Go build without a web build).
- `Dockerfile` and `Makefile`.

Use `shared/kit` for SQLite, snapshots, photos and HTTP errors, and
`shared/ui` through `@ui/` (see the `shared-ui` skill).

## Wiring it in

1. **`docker-compose.yml`:** a service with no `ports`, the same `logging` cap
   as the others, and `./data/<name>:/data`.
2. **`gateway/Caddyfile`:** `redir /<name> /<name>/` and
   `handle_path /<name>/*` to `<service>:8080`. `handle_path` strips the
   prefix.
3. **`gateway/Caddyfile.dev`:** `handle /<name>/*` (Vite expects the prefix) to
   `host.docker.internal:<vite port>`, with `header_up Host localhost`.
4. **`gateway/site/index.html`:** an entry in `apps`. An `icon` names a
   `<symbol>` in that file, so add one or leave the icon out.
5. **`deploy.sh`:** a `case` line, plus the app in both usage strings and the
   header comment.
6. **Root `Makefile`:** add the app to `dev`, including the readiness `curl`
   for its summary, and to `test`. Pick ports nothing else uses. Humidity has
   8080 and 5173 and glaze has 8081 and 5174, so the next app gets 8082 and
   5175. Set the backend's `ADDR` and Vite's port and proxy target to match.
7. **Docs:** `docs/apps/<name>/README.md` (an overview and a Develop section
   like glaze's) and `design.md`, linked from `docs/README.md`. Update the
   status table, the diagram and the repo layout in `docs/architecture.md`.
8. **Backups:** nothing to do, provided snapshots go to `/data/backups`. The
   backup service finds `data/<name>/` by itself.

## The dev environment, from the start

- `make -C apps/<name> dev` works from a fresh clone. The Makefile installs
  `node_modules` itself.
- It needs no hardware, accounts or secrets.
- Its data stays in `./data`, which `.gitignore` already covers (`/apps/*/data/`).
- The backend and Vite listen on all interfaces, and Vite accepts `*.ts.net`
  hosts (copy glaze's `server` block).

## Finish

Use the `verify` skill. Also check that the homepage tile shows the app's
summary and that the arm64 image builds.

Tell the human what the first deploy needs: `./deploy.sh <name>` and a
redeploy of the gateway for the new route and tile. If the app will hold
anything that can't be recreated, backups have to be working before it holds
real data.
