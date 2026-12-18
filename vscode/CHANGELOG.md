# Changelog

## 7.2.0.1

- Lareton config helper rebuilt against js-websocket 9.8.0.

## 7.2.0

Tracks upstream 7.2.0 (covers 7.0.0 to 7.2.0).

- code-server updated from 4.107.0 to 4.139.1.
- Claude Code keeps its settings and credentials in the app's data folder
  (`/data/claude`), so a login survives restarts and updates; existing
  `~/.claude` files are copied over once. The documentation has a new
  section on AI coding assistants.
- The `~/.ssh` link no longer ends up nested as `~/.ssh/.ssh`.
- Default editor settings use the current telemetry and terminal profile
  keys. Settings still equal to a previous default are updated on start.
- Bundled ESPHome 2026.9.0 and yamllint 1.38.0; extensions updated
  (Log File Highlighter 3.5.2, Prettier 12.4.0, ESPHome 2026.4.0, YAML
  1.24.0, Error Lens 3.28.0). The `lareton` CLI is updated to 5.7.0.
- Downloads now fail the build on HTTP errors, and script fixes from
  upstream (package index update, mosquitto and MySQL client config).
- The app maps the local apps and all app configuration folders with the
  `local_apps` and `all_app_configs` names instead of the deprecated
  `addons` and `all_addon_configs`; they stay at `/addons` and
  `/addon_configs` inside the editor.
- The s6 user bundle moves to `user-bundles.d`; the app builds on the
  Lareton Debian base image trixie-2026.11.0.

## 6.1.2

- Lareton Config Helper 2.2.3: language client now uses
  `@laretontechnologies/js-websocket` 9.6.3, and the legacy compatibility
  bridge (pre-fork environment fallbacks, settings section, secret
  migration) has been removed. The add-on already provides the native
  `LARETON_SERVER`/`LARETON_TOKEN` environment, so no configuration change is
  needed.

## 6.1.1

- Lareton Config Helper 2.2.1: connect prompts, URL validation messages
  and schema hover examples now show the native web port (1702).

## 6.1.0

- The YAML editing extension is now Lareton Config Helper (built from the
  org `config-helper` repository, installed from its release asset):
  `lareton` language id and editor settings, native `LARETON_SERVER`/
  `LARETON_TOKEN` environment (legacy names still honored by the extension),
  telemetry removed. Persisted copies of the previous extension are
  cleaned up on first start.

## 6.0.1

- Initial Lareton port of the Studio Code Server add-on (upstream 6.0.1,
  bundling code-server 4.107.0).
- The CLI inside the terminal is now the Lareton `lareton` CLI.
- The old configuration location convenience symlink is now `/lareton`
  (pointing at `/config`).
- Builds locally from the Lareton Debian base image.
