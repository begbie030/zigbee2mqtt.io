# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

The [Zigbee2MQTT](https://zigbee2mqtt.io) documentation site, built with [VuePress v2](https://v2.vuepress.vuejs.org/). Content lives as Markdown under `docs/`; the ~1700 device pages under `docs/devices/` are auto-generated from `zigbee-herdsman-converters` rather than written by hand.

## Commands

Use Node.js 18 (`nvm use` reads `.nvmrc`). Install deps with `npm ci`.

```bash
npm run dev              # VuePress dev server with hot reload, excludes docs/devices (fast)
npm run dev:devices      # dev server including all device pages (slow, needs more memory)
npm run build             # production build -> dist/
npm run docgen            # regenerate docs/devices/*.md + supported-devices data from zigbee-herdsman-converters
npm run test               # run docgen/tests (check-device-images, check-links, check-device-image-size, check-notes-commet)
```

Single-device dev mode (useful when editing one device's notes):

```bash
npx cross-env INCLUDE_DEVICE=<device-filename-without-.md> npm run dev
# e.g. npx cross-env INCLUDE_DEVICE=TS011F_plug_1 npm run dev
```

Custom dev port: `npx cross-env DEV_PORT=<port> npm run dev` (default 8080).

Note: `check-links` (part of `npm run test`) walks the built VuePress output, so run `npm run build` before `npm run test` if you need link checking to be meaningful. CI (`.github/workflows/build-deploy.yml`) always runs `npm run test` on push/PR, but only runs `npm run build` on `master`/`develop`.

There is no separate lint script; `.editorconfig` sets 2-space indentation (LF, trimmed trailing whitespace, except `.md`/`.pug` files, which preserve trailing whitespace since two trailing spaces = Markdown line break).

## Architecture

**Two content sources feed `docs/`:**
1. Hand-written Markdown for guides (`docs/guide/`, `docs/advanced/`, `docs/getting_started/`, `docs/how_tos/`, `docs/information/`, `docs/externalConvertersExample/`).
2. Auto-generated device pages (`docs/devices/*.md`), produced by `docgen/` from the `zigbee-herdsman-converters` npm package (pinned version in `package.json`). Never bulk-hand-edit `docs/devices/*.md` — see below.

**`docgen/` pipeline** (`docgen/index.ts` is the entrypoint, run via `npm run docgen`):
- `utils.ts` exposes `allDefinitions`, all device definitions from `zigbee-herdsman-converters`.
- `remove-obsolete-devices.ts` deletes pages for devices no longer in the converters package.
- `generate_device.ts` renders each device's page (frontmatter, spec table, image, options, exposes) via `generatePage`/`getImage`/`getAddedAt` from `utils.ts`, `device_page_options.ts`, and `device_page_exposes.ts`.
- `device_page_notes.ts` injects vendor/model-specific canned warnings (e.g. AwoX network-stability notice, Hue pairing instructions, Sengled end-device notice) by matching on `vendor`/`model`/`exposes`.
- `generate_supported-devices.ts` writes the aggregate device list consumed by the Supported-Devices overview page.
- Device generation runs throttled to 20 concurrent (`throat`) since it processes ~1700+ devices.
- `missing_device_images.ts` (via `npm run download-missing-device-images` / `move-missing-device-images` / `prepare-missing-device-images`) handles fetching/organizing device photos.

**Device page "Notes" section is the one hand-editable part of a generated file.** Each `docs/devices/*.md` has:
```
<!-- Notes BEGIN: You can edit here. Add "## Notes" headline if not already present. -->
...free-form notes...
<!-- Notes END: Do not edit below this line -->
```
`generate_device.ts` parses out exactly this block from the existing file before overwriting, and reinserts it — everything else in the file is regenerated and any manual edits to it are lost on the next `npm run docgen`. Do not use `##` h1/h2 headings inside the Notes section (docgen comment enforces this; `check-notes-commet.ts` test checks for the marker comments themselves).

**Frontend/config:**
- `vuepress.config.ts` is the VuePress config (theme, plugins, page patterns). `EXCLUDE_DEVICES`/`INCLUDE_DEVICE` env vars control which of `docs/devices/*.md` get built, for fast local iteration.
- `getBase.ts` computes the site base path; `develop` branch content is served under `/develop/` (`isDevelop` = `DEVELOP_BRANCH` env var, currently commented out in CI).
- `navbar.ts` / `sidebar.ts` define top navigation and per-section sidebars.
- `docs/.vuepress/` holds VuePress-specific enhancements: `client.ts`, `components/` (Vue components registered into pages), `styles/` (SCSS, incl. `palette.scss` for theme colors).
- `supported-devices-component/` is a standalone Vue component (`SupportedDevices.vue` + `filters.vue`, `multi-select.vue`, `device.vue`, `infinite-scroll.vue`) registered into VuePress via `registerComponentsPlugin` in `vuepress.config.ts`, rendering the searchable/filterable Supported-Devices overview page from the JSON produced by `generate_supported-devices.ts`.
- `public/` holds static assets (favicons, images) copied as-is into the build.

## CI

`.github/workflows/build-deploy.yml` runs on every push/PR: installs deps (cached on `package-lock.json` hash), builds only on `master`/`develop`, always runs `npm run test`, and deploys `dist/` to the `gh-pages` branch only from `master`.
