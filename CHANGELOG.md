# Changelog

All notable changes to Summa are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). The app, backend and landing site
share one version, kept in `app/pubspec.yaml`, `backend/pyproject.toml` and
`landing/package.json`.

## [1.0.0] - 2026-11-24

First release of Summa, a personal-accounting app (expenses, installments and
assets) for Iran.

### Added
- An English locale next to Persian, with a language picker under Privacy and
  security, English digits, separators and Shamsi month names, and a
  left-to-right layout. The landing site is in English.
- Every doc, phase doc, the README and AGENTS.md in English, with screenshots
  retaken from the English app.
- CI on pull requests. A pull request that touches the landing site builds and
  tests the preview, and a merge to main publishes it.

### Fixed
- gRPC stubs regenerated for grpcio 1.85.4.
- The landing import test configures both en and fa.

### Known limitations
- Server-generated text is not in English yet (it needs a proto locale field),
  the language choice does not survive a reinstall, the landing site has no
  language switch, and not every screen has had an LTR review. See
  `docs/phases/phase-19-english.md`.

[1.0.0]: https://github.com/CtrlAltDevelop/summa/releases/tag/v1.0.0
