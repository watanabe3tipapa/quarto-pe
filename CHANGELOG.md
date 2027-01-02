# Changelog

I document all notable changes to this project in this file.

I follow the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format
and adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- English SVG variants (`*-en.svg`) for the README banner, site-structure diagram, and section headings so `README_en.md` no longer shows Japanese artwork

### Fixed

- Fix the narrow README banner clipping its first and last pipeline boxes off-canvas by stacking the pipeline vertically, and terminate the narrow structure diagram with the GitHub Pages box instead of a dangling arrow
- Wire the narrow-dark banner and structure sources into the `<picture>` elements with a combined dark-and-narrow media query so those files are reachable

## [0.0.11] - 2027-01-02

### Added

- SVG illustrations on the LP (site-structure hero art, edit-to-publish pipeline diagram, and four-step route diagram)
- Advanced handbook page "q2コマンド・ハンドブック" (`guide/advanced/q2-commands.qmd`), measured against `q2 2.0.56`

### Fixed

- Stop the LP rendering blank by removing page-wide `:has()` rules that halted painting in this environment
- Remove the empty left pane on the LP by hiding the sidebar elements and strengthening the LP grid selector over Bootstrap's floating template
- Fix narrow-screen grid overflow on the LP (500px-minimum body track replaced with a viewport-based track)

## [0.0.10] - 2026-12-28

### Added

- Monty guide for safe Python execution

### Changed

- Unify page titles, headings, and metadata across the site
- Move the table of contents to the left sidebar
- Remove README contact sections and apply LP review fixes

### Fixed

- Stop the TOC column overlapping the body

## [0.0.9] - 2026-12-23

### Added

- Initial project setup with Quarto website
- Comprehensive `_quarto.yml` reference documentation
- English and Japanese README (bilingual)
- CODE_OF_CONDUCT.md (EN/JA)
- SECURITY.md (EN/JA)
- CHANGELOG.md
- MIT LICENSE
- Issue templates (bug report, feature request)
- Pull request template
- GitHub Actions CI/CD for GitHub Pages deployment
- Custom domain support (CNAME, .nojekyll)
- Advanced guide pages "Docker SandboxesでQuartoを使う" (`guide/advanced/docker-sandboxes.qmd`) and "Montyで安全にPythonを動かす" (`guide/advanced/monty.qmd`), verified end-to-end in real `sbx` sandboxes
- Advanced handbook page "q2コマンド・ハンドブック" (`guide/advanced/q2-commands.qmd`), measured against `q2 2.0.56`
- Version badges on the LP (Quarto, Python, and live CI status)

### Changed

- Deploy GitHub Pages via GitHub Actions (`workflow` build type) instead of the legacy branch/`docs` source; pin Quarto 1.11.10 and bump CI actions to their latest majors

- Move content pages into `guide/` and rename them semantically (`basics`, `yaml-examples`, `yaml-templates`, `execution`, `structure`, `notation`); move the sign-in demo to `examples/`
- Move build output from `docs/` to `_site/` and stop tracking generated files (HTML output, caches, figures, and local RStudio state)
- Split `_quarto-yml-reference.md` into the `guide/reference/` pages and publish them as part of the site
- Render HTML only; remove per-page PDF output and the TinyTeX step from CI
- Centralize shared front matter in `_quarto.yml` and `guide/_metadata.yml`
- Rewrite the prose in active voice and fix typos throughout

### Removed

- Tracked generated files under `docs/`, `*_cache/`, and `*_files/`
- `DEV-MEMO.md` and the unused images `assets/IMG_quarto_publish_gh-pages.jpg` and `assets/UC900.jpg`

### Fixed

- Correct `lang: jp` to `lang: ja`, `Github` to `GitHub`, and `Q markdown` to `Quarto Markdown`
- Fix the broken `quarto_check.jpg` image link and remove the stale `CNAME` resource entry
- Complete the typo and active-voice pass across the README and guide pages (including the long-vowel spelling of インストーラー)

[Unreleased]: https://github.com/watanabe3tipapa/quarto-pe/compare/v0.0.11...HEAD
[0.0.11]: https://github.com/watanabe3tipapa/quarto-pe/releases/tag/v0.0.11
[0.0.10]: https://github.com/watanabe3tipapa/quarto-pe/releases/tag/v0.0.10
[0.0.9]: https://github.com/watanabe3tipapa/quarto-pe/releases/tag/v0.0.9
