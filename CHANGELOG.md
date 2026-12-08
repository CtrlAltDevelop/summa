# Changelog

All notable changes to Summa are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). The app, backend and landing site
share one version, kept in `app/pubspec.yaml`, `backend/pyproject.toml` and
`landing/package.json`.

## [1.0.2] - 2026-12-08

Dependency updates, no new features.

### Changed
- Dependencies: material_ui 1.12.0 and grpc 5.2.1 for the app; Vite 8.4.1 for
  the landing site; django 6.1.4 or newer, uvicorn, pyjwt 2.15.1 or newer,
  fakeredis and pytest-django 4.14.0 or newer for the backend; the shared
  Flutter Android CI workflow.

## [1.0.1] - 2026-12-01

Maintenance release: newer toolchains and dependencies, no new features.

### Added
- This changelog.
- CI, license and stack badges in the README.

### Changed
- The backend requires Python 3.15. The code uses 3.15 syntax, ruff and mypy
  target 3.15, and `backend/uv.lock` records the resolved dependencies.
- CI uses the shared `CtrlAltDevelop/ci-workflows` workflows: the backend is
  tested on Python 3.15 and the app is checked with Flutter 3.50.0. CI and the
  landing preview run only on pull requests into main.
- Dependencies: actions/setup-node 7, actions/upload-pages-artifact 5 and
  actions/deploy-pages 5; Vite 8.4.0 and Vitest 5.1.2 for the landing site;
  django-unfold 0.110.1, websockets 17.4, watchfiles 1.3.0, pytest 9.2.0 and
  mypy-protobuf 5.1.0 or newer for the backend; grpcio 1.86.0 in the backend
  lock.

### Fixed
- gRPC stubs regenerated for grpcio 1.86.0, so `manage.py protos --check`
  passes on a fresh install again.
- The app and docs tests compare file paths portably.
- The Flutter app uses the split `material_ui` and `cupertino_ui` packages so
  Flutter 3.50 analysis remains clean under the shared verification workflow.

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

[1.0.2]: https://github.com/CtrlAltDevelop/summa/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/CtrlAltDevelop/summa/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/CtrlAltDevelop/summa/releases/tag/v1.0.0
