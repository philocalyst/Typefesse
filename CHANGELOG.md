# Changelog

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] – 2025-08-06

### Added
- A unified `info.toml` consolidating all project metadata (license, description, contributors, trademark, etc.).
- A `CONTRIBUTING.md` with guidelines for contributing to the font.
- An `assets/` directory:
  - Moved the specimen PDF to `assets/TYPEFESSE-Specimen.pdf`.
  - Relocated all documentation images under `assets/images/`.
- A `font/` directory containing all source UFOs, feature files and fontinfo.

### Changed
- Updated `README.md` and `FONTLOG.md` to reflect the new structure and current project details.
- Slimmed the repository by removing macOS metadata (`.DS_Store`, resource forks) across folders.
- Reduced duplicate metadata by removing in-file docs in favor of `info.toml`.

### Removed
- Legacy metadata and docs: `COPYRIGHT.md`, `METADATA.yml`, `TRADEMARKS.md`, `Readme.txt`.
- All binary font distributions under `Fonts/` (`.otf`, `.woff`, `.eot`, etc.).

### Fixed
- Corrected the assets directory structure so that documentation PDFs and images resolve correctly in new paths.

---

[1.0.0]: https://github.com/REPO_OWNER/PROJECT_NAME/compare/...v1.0.0 (Comparing agaisnt the start of the project)
