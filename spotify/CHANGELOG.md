# Changelog

## 0.19.0

- Update to upstream 0.19.0: new `access_token` option to log in to a
  Spotify account with a token; librespot keeps its credentials in
  `/data/system-cache`. Clear the option and restart to drop them.

## 0.18.0

- Initial Lareton port of the Spotify Connect add-on (upstream 0.18.0,
  bundling librespot 0.8.0 built from source).
- Default Spotify Connect device name is now "Lareton".
- Builds locally from the Lareton add-on base image; Alpine package pins
  removed to match the Lareton base.
