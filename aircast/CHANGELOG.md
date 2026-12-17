# Changelog

## 5.2.3

- Update to upstream 5.2.3: AirConnect 1.12.4.
- The s6 user bundle moves to `user-bundles.d`, so the app now builds from
  the Lareton Debian base `trixie-2026.11.0` (s6-overlay 3.2.3.2).
- Map the app's own configuration folder with the `app_config` name
  instead of the deprecated `addon_config` (same folder, no warning on
  start).

## 5.1.1

- Initial Lareton port of the AirCast add-on (upstream 5.1.1).
- Legacy configuration migration now reads from the Lareton configuration
  mount (`/lareton`).
- Builds locally from the Lareton Debian base image.
