---
name: shared-ui
description: Build or change UI in any atelier app or the homepage so that everything looks like one product. Covers using shared/ui tokens and components, adding app-specific colours, and moving a component into shared/ui when a second app needs it. Use before building a control, layout or style, or before editing anything in shared/ui.
---

# Working with shared/ui

## What's there

| File | What it is |
|---|---|
| `tokens.css` | The "tide" palette, fonts and sizes as CSS variables, light and dark |
| `base.css` | Base element styles |
| `http.ts` | The API client, which works under the app's URL prefix |
| `messages.ts`, `MessageBar.vue` | The message bar along the bottom, with Undo |
| `Choice.vue` | A row of chips, one of them chosen |
| `PreciseSlider.vue`, `slider.ts` | The careful slider, with its maths kept pure |

Apps import these as `@ui/...`. The alias is set in each app's
`vite.config.ts` and `tsconfig.app.json`. The homepage loads `tokens.css` and
`base.css` from `/ui/`, which the gateway serves.

List the folder before relying on this table, because it changes.

## Before building something

1. Look in `shared/ui/` and in the other app's `web/src/components/` for a
   control or layout that already does the job.
2. If one exists in `shared/ui/`, use it. If the only one is in another app and
   you need it too, move it (see below). Don't copy it.
3. Style with the tokens. An app adds its own colour only for something no
   other app shows, such as humidity's dryness scale, and builds it from the
   tokens.

## Moving a component into shared/ui

1. Move the file, don't copy it, and point the original app at `@ui/`.
2. Anything specific to one app becomes an option or stays in that app. For
   example, the dryness slider's "trim band" label is an option.
3. The app it came from must behave exactly as before. Check it in the
   browser, not just with the tests.
4. Pure logic gets unit tests. They run in an app's vitest, the way
   `slider.ts` is tested in `apps/humidity/web/src/slider.test.ts`.
5. Update the shared code table in `docs/architecture.md` if what the folder
   holds has changed.

## What a change here affects

A change to `shared/ui/` reaches every app and the homepage:

- Check each of them at phone width, in light and dark mode.
- Root `make test` lints `shared/ui` using humidity's ESLint config.
- On the Pi, each app embeds its own copy at build time and the gateway image
  carries the homepage's. Tell the human which images need redeploying (often
  all of them) for the apps to look the same again.
