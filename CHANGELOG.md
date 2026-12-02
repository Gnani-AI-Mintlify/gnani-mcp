# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Versions before 0.2.2 are not listed here; see the [GitHub tags](https://github.com/Gnani-AI-Mintlify/gnani-mcp/tags).

## [0.2.2] - 2026-12-02

### Removed

- **BREAKING: the voice cloning tools `gnani_vc_generate_embedding` and `gnani_vc_synthesize`.** The server now has 8 tools instead of 10. This was done in a patch release, so upgrading from 0.2.1 removes the tools without a version warning. Voice cloning is still available through the Gnani API and the `gnani-vachana` Python SDK.

### Added

- **21 new `timbre-v3.0` voices (VAC-584).** `timbre-v3.0` now has 34 voices, each speaking all ten languages. `gnani_tts_list_voices` and the `gnani_tts_synthesize` tool description list all of them.
- **Timbre v3.0 speed range (VAC-559).** `speed` accepts `0.8` to `1.2` on `timbre-v3.0`. `timbre-v2.5` stays at `0.85` to `1.15`. A value outside the range of the selected model is refused before the request is sent.
- **Word boosting on `prisma-v2.5`.** `bias_list` and `bias_score` are supported. Local audio files over 10 MB are streamed through the presigned batch upload.

### Changed

- **`speed` is optional.** It used to default to `1.0` and was always sent. It now defaults to `None` and is left out of the request when unset.

### Fixed

- `gnani_stt_batch_transcribe` sends `config.model` as `prisma-v2.5`, the spelling used in the docs.

## [0.2.1] - 2026-11-05

See the [GitHub tag](https://github.com/Gnani-AI-Mintlify/gnani-mcp/releases/tag/v0.2.1).
