# Changelog

## 2.1.1

- Remove the legacy built-in wake word model from the bundled set. Built-in
  options are now Hey Jarvis / Hey Mycroft / Hey Rhasspy / Alexa; custom
  models (including the upcoming Lareton wake word) load from
  `/share/openwakeword`.

## 2.1.0

- Initial Lareton port of the openWakeWord add-on (upstream 2.1.0).
- Builds locally from the Lareton Debian base image.
- Wyoming discovery announces to Lareton core.
