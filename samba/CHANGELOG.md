# Changelog

## 12.11.0.2

- Log timestamps now come from the Supervisor (`log_format: timestamp`),
  as upstream 12.11.0 does: app scripts log level and message only, and
  wsdd uses its short log format.
- Still upstream 12.11.0 and Samba 4.23.8; our rebuild takes the next
  fourth number.

## 12.11.0.1

Lareton rebuild of upstream 12.11.0. Our rebuilds of an unchanged upstream
version take a fourth number (12.11.0.1, 12.11.0.2, ...): a `-N` suffix
would sort as older than 12.11.0, so the update would not be offered as one.

- Uses upstream's s6 `user-bundles.d` service layout. The services, their
  start order and the `netbios` and `network_discovery` switches behave as
  before; start-up no longer logs the s6 layout deprecation warning.
- Builds on the Lareton base image 3.24-2026.11.0 (Alpine 3.24.4,
  s6-overlay 3.2.3.2), the base upstream uses for 12.11.0. Samba stays at
  4.23.8.
- Supervisor-side log timestamps (`log_format`) are still not carried over.

## 12.11.0

- The `addons` and `addon_configs` shares are now named `local_apps` and
  `app_configs`. Stored `enabled_shares` values are migrated automatically on
  start, and the old share names stay exposed (pointing at the same
  directories) so existing connections keep working. Connecting to an old
  share name logs a warning naming the share to switch to.
- New option `network_discovery` (default on): turn it off to stop
  advertising the host through Web Services Dynamic Discovery. Shares stay
  reachable by hostname or IP address.
- Uses the `local_apps` and `all_app_configs` folder mappings.
- Clean shutdown: the container exits with code 0 when its services are
  stopped with SIGTERM, so the Supervisor no longer warns on stop or restart.
- The share password is handed to `smbpasswd` with `printf`, and the
  interface list reaches `jq` as a variable (passwords and interface names
  with special characters no longer break start-up).
- Now builds from the Lareton base image 3.24-2026.08.0 (Alpine 3.24, current
  Samba 4.x packages) instead of the add-on base image, matching what
  upstream builds this add-on from.
- Tracks upstream 12.11.0 (covers upstream 12.9.0 and 12.10.0). Not carried
  over yet: Supervisor-side log timestamps (`log_format`), which the Lareton
  Supervisor does not provide, so log lines keep their own timestamps; and
  the s6 `user-bundles.d` service layout, which needs a newer base image.

## 12.8.2

- Rebuilt on Lareton add-on base 19.0.0 (Alpine 3.22). No functional change.

## 12.8.1

- Initial Lareton port of the Samba share add-on (upstream 12.8.1).
- Config share serves the Lareton configuration mount (`/lareton`).
- Builds locally from the Lareton add-on base image.
