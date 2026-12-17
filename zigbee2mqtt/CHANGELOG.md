# Changelog

## 2.14.4.1

- Update to upstream 2.14.4-1: Zigbee2MQTT 2.14.4 (2.13.0 through 2.14.4).
- The Lareton `/ssl` directory is mounted read-only, so certificates kept
  there can be used for MQTT TLS and the frontend.
- Map the app's own configuration folder with the `app_config` name
  instead of the deprecated `addon_config` (same folder and path).
- Our rebuilds now take a fourth number (`2.14.4.1`) instead of a `-N`
  suffix, which sorts as older; the bundled Zigbee2MQTT release is pinned
  in the Dockerfile.

## 2.12.1-2

- Debrand user-visible upstream-core strings at image build time
  (`debrand/transform.mjs`): settings-schema titles/descriptions (these drive
  the frontend settings page), backend log/error strings, and both served
  frontend bundles including the onboarding page (precompressed `.br`
  variants are regenerated).
- Settings-schema placeholder default/examples for the discovery topics now
  show the Lareton core prefix (`lareton` / `lareton/status`), matching the values
  the app already pins at startup.
- No wire-protocol changes: the application's settings keys, its
  MQTT-discovery topics and payload keys are untouched.

## 2.12.1-1

- Initial Lareton port of the Zigbee2MQTT add-on (upstream 2.12.1-1, Zigbee2MQTT 2.12.1).
- MQTT discovery topic and status topic default to the Lareton core discovery
  prefix (`lareton` / `lareton/status`) so discovered devices appear in Lareton
  out of the box.
- Data path lives on the Lareton configuration mount (`/config/zigbee2mqtt`).
- Builds locally from the Lareton base image; Zigbee2MQTT itself is fetched from
  the upstream Koenkk/zigbee2mqtt release tarball at build time.
