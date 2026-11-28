---
name: verify
description: Check that a change to atelier really works before calling it done. Runs make test, then the real app with simulated hardware behind the gateway at phone width, and reports what was and wasn't tested. Use after any change to an app, the gateway, shared code, Docker or the dev setup.
---

# Verify a change

`make test` has to pass, but it doesn't show that a change works. Unit tests
can't see URLs, the gateway, Docker builds or the browser.

## 1. Run the checks

From the repo root, `make test`. Formatting, lint and types count as failures.
While iterating on one app, `make -C apps/<name> test` is faster, but finish
with the root one: it also lints `shared/ui`, vets `shared/kit` and tests the
backup image.

## 2. Run the real thing where the change crosses a boundary

| The change touches | Check it like this |
|---|---|
| API routes, the URL prefix, the router, the manifest, `fetch` paths | `make dev`, then use the app at `http://localhost:8000/<name>/`, through the gateway rather than on Vite's own port |
| `gateway/Caddyfile.dev` or the homepage | `make dev`. Every homepage tile shows its summary line |
| `gateway/Caddyfile` (the Pi's) | `docker build -f gateway/Dockerfile .`, which validates it. `make dev` never uses this file, so say its routes are unchecked |
| A Dockerfile, Go or npm dependencies, the embedded web build | `docker build --platform linux/arm64 -f apps/<name>/Dockerfile .`, the build `deploy.sh` does. Never push it |
| humidity's sensor, pump or screen | `make -C apps/humidity dev` runs all three simulated. Set a target above the shelf's humidity to see the pump work. The screen is drawn to `apps/humidity/data/screen.png`, so open it |
| `backup/` | `make test` runs `backup/test.sh` in the image |
| The Makefiles or dev setup | See step 4 |

## 3. Use it at phone width

When people will see the change, open it through the gateway at about 390px
wide. Go through the changed flow, including what someone sees when it fails,
in both light and dark mode.

The studio uses plain HTTP. `localhost` counts as a secure context, but
`http://<machine>.<tailnet>.ts.net` doesn't, so a feature can work on your
machine and fail on a phone. Check any new browser API, such as
`navigator.clipboard`, `crypto.randomUUID`, service workers or the camera
through `getUserMedia`. The file-input camera picker works without HTTPS.

If you can't drive a browser, say so. Give the human the URL
(`http://<this-machine>.<tailnet>.ts.net:8000/<name>/` from a phone) and the
exact steps to try.

## 4. Check the dev environment hasn't got harder

When the change touches a Makefile, a Vite config, ports or dependencies:

- `make dev` still starts everything from a fresh clone with one command, and
  needs nothing beyond Go, Node and Docker.
- It still listens on all interfaces and accepts tailnet names.
- Removing the app's `./data` still starts it over. Ask before deleting
  `./data` if the human might have entered things there.

## 5. Report

Say what you ran and what you saw. Name what you couldn't check, which always
includes anything that exists only on the Pi: the real sensor, pump and screen,
Tailscale Serve, R2 and healthchecks.io. For each of those, give the human the
exact steps to check it.
