# Changelog

## [0.4.1] - Unreleased

### Added
- SBOM support: every built wheel now embeds a CycloneDX SBOM (PEP 770) via `python-sbom[setuptools]`, recording the package's dependencies, license and supplier.
- CI: SBOM validation with `python-sbom validate` in a new `packaging` job building the package on Python 3.11-3.14 (`django.yml`), plus the same check in the publish workflow, with `dist/` uploaded as an artifact.
- Source builds and installs on Python 3.9/3.10 keep working: an environment marker in `[build-system].requires` skips `python-sbom` there, so the package builds without the SBOM (embedding it requires Python >= 3.11).
- CI: Django 5.2 LTS added to the test matrix (excluded on Python 3.9, which Django 5.2 does not support).

## [0.4.0] - 2026-08-09

### Added
- Django 6.1 support, including the new `MAILERS` setting: `GotifyEmailBackend` can now be configured as a `MAILERS["default"]["BACKEND"]` with `base_url`, `app_token`, `client_token`, and `fail_silently` as `OPTIONS`.
- Python 3.14 added to the CI test matrix.
- Version-gated tests for mailers-based construction and the absence of the `fail_silently` deprecation warning on Django 6.1+.

### Changed
- `GotifyEmailBackend.__init__` no longer passes `fail_silently` to `BaseEmailBackend.__init__` (deprecated in Django 6.1); it is stored as a local `self.fail_silently` attribute instead. The `alias` kwarg is forwarded to `super().__init__()`.
- `GotifyEmailBackend` resolves `base_url`/`app_token`/`client_token` defaults with the `is None` pattern (explicit empty strings no longer fall through to settings), matching `get_gotify_client()`.

## [0.3.1] - 2026-07-06

### Added
- `django_gotify.__version__` module attribute.

### Changed
- `check_connection()` now builds its client via `get_gotify_client()` internally.

## [0.3.0] - 2026-07-06

### Added
- `check_connection()` and `get_gotify_client()` in `django_gotify.utils` — reusable programmatic API.
- `ruff` configuration for linting and formatting (`pyproject.toml`).
- `mypy` configuration (`pyproject.toml`).
- `.pre-commit-config.yaml` with `ruff` hooks.
- GitHub issue templates (bug report, feature request) and PR template.
- CI step: `ruff check` in `django.yml`.

### Changed
- `GotifyEmailBackend` and `GotifyLogHandler` now construct clients via `get_gotify_client()`.
- `check_gotify` management command delegates to `check_connection()`.
- Gotify dependency pinned to `>=0.5.0,<0.7.0` in `setup.cfg`, `==0.6.0` in `requirements.txt`.

## [0.2.0] - 2026-07-06

### Added
- `AppConfig` (`django_gotify.apps.DjangoGotifyConfig`) for proper Django integration.
- Management command `check_gotify` to verify Gotify server connectivity.
- Public exports from `django_gotify`: `GotifyEmailBackend`, `GotifyLogHandler`.
- Comprehensive test coverage: fail_silently, log priority levels (DEBUG→CRITICAL), management command.

### Changed
- `GotifyEmailBackend.write_message` renamed to `_write_message` (private API).

## [0.1.0] - 2024-05-22

### Added
- Initial release of `django-gotify`.
- `GotifyEmailBackend` for sending emails via Gotify.
- `GotifyLogHandler` for sending Django logs to Gotify.
- Support for message priority via `X-Gotify-Priority` header in emails.
- Support for Markdown content via `X-Gotify-Markdown` header or `markdown` content subtype.
- CI/CD workflow for testing with multiple Python and Django versions.

### Fixed
- Fixed CI workflow to correctly handle Django 5.0 compatibility with Python versions.
