# Changelog

## 4.1.4

- Update to upstream 4.1.4: Plex Media Server 1.43.6.11212.
- The s6 user bundle moves to `user-bundles.d`, so the app now builds from
  the Lareton Debian base `trixie-2026.11.0` (s6-overlay 3.2.3.2).

## 4.1.0

- Initial Lareton port of the Plex Media Server add-on (upstream 4.1.0,
  bundling Plex Media Server 1.43.2.10687).
- Server friendly name and device info now report "Lareton".
- Builds locally from the Lareton Debian base image.
