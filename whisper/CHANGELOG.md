# Changelog

## 3.9.0

Tracks upstream 3.9.0 (covers 3.6.0 to 3.9.0).

- Speech recognition updated to `wyoming-faster-whisper` 3.12.0 with
  wyoming 1.12.0, transformers 5.23.0, onnx-asr 0.12.0, FunASR 1.4.29,
  onnxruntime 1.32.0, CTranslate2 4.9.1, sherpa-onnx 2.0.3 and PyTorch
  2.15.0 (torchaudio is no longer installed).
- With `model` and `stt_library` on `auto`, English, German, Spanish,
  French, Hungarian, Italian, Dutch, Polish, Portuguese and Romanian use
  the Fluid Speech Pro model (a parakeet v3 fine-tune, about 800 MB on
  first start); Bulgarian and Slovak use Canary with at least 5 GB of
  memory, and Lithuanian uses LT_ausys. To keep a previous model, set it
  as a custom model (see the documentation).
- With `sherpa_streaming`, German, Spanish and French use their streaming
  Kroko models, like English.
- Speech recognition uses one thread per physical CPU core, and the sherpa
  and onnx-asr backends no longer keep CPU cores busy after a transcript.
- On x86-64, the app stops with a clear message when the CPU lacks
  x86-64-v2 (common with a virtual machine's default CPU type).
- Downloaded models (including sherpa models and model blobs) are left out
  of backups and downloaded again when needed.
- The s6 user bundle moves to `user-bundles.d`; the app builds on the
  Lareton Debian base image trixie-2026.11.0.

## 3.5.3

Tracks upstream 3.5.3 (covers 3.5.1 to 3.5.3).

- Shuts down cleanly when the add-on is stopped.
- Leaves the "Starting" state sooner: the health check runs every 5 seconds
  during start-up, then every 30 seconds.
- Speech recognition components updated and pinned to exact versions
  (faster-whisper 1.2.1, ctranslate2 4.8.1, onnxruntime 1.29.0, sherpa-onnx
  1.13.6, funasr 1.4.3, torch 2.7.1); they are installed in a virtual
  environment inside the image.
- ONNX Runtime telemetry is switched off: newer versions send usage data to a
  remote server by default.
- Uses the `app_config` folder mapping.
- Base image moved to Debian trixie-2026.08.0.

## 3.5.0

- Initial Lareton port of the Whisper add-on (upstream 3.5.0).
- Builds locally from the Lareton Debian base image.
- Wyoming discovery announces to Lareton core.
