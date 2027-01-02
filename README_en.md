<!-- badges -->
[![License](https://img.shields.io/github/license/watanabe3tipapa/quarto-pe.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/watanabe3tipapa/quarto-pe.svg)](https://github.com/watanabe3tipapa/quarto-pe/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/watanabe3tipapa/quarto-pe/main.svg)](https://github.com/watanabe3tipapa/quarto-pe/commits/main)
[![Maintenance](https://img.shields.io/badge/Maintenance-Active-brightgreen.svg)](https://github.com/watanabe3tipapa/quarto-pe)
[![Changelog](https://img.shields.io/badge/Changelog-Keep%20a%20Changelog-green.svg)](CHANGELOG.md)
[![Version](https://img.shields.io/badge/version-v0.0.11-212529)](CHANGELOG.md)
[![Quarto](https://img.shields.io/badge/Quarto-1.11.10-2780e3?logo=quarto&logoColor=white)](https://quarto.org)
[![Build and Deploy Quarto Site](https://github.com/watanabe3tipapa/quarto-pe/actions/workflows/static.yml/badge.svg)](https://github.com/watanabe3tipapa/quarto-pe/actions/workflows/static.yml)

<picture><source media="(prefers-color-scheme: dark) and (max-width: 639px)" srcset="assets/readme/banner-narrow-dark-en.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/readme/banner-wide-dark-en.svg"><source media="(max-width: 639px)" srcset="assets/readme/banner-narrow-light-en.svg"><img alt="quarto-pe — a personal reference for Quarto configuration and notation" src="assets/readme/banner-wide-light-en.svg" width="100%"></picture>

[日本語](README.md) | [English](README_en.md)

# quarto-pe

This project collects **Quarto `_quarto.yml` notation** and **Quarto Markdown syntax** as a personal reference.

You can use the guides as a cheat sheet for Quarto project configuration: they cover `project`, `format`, `defaults`, `book`, `website`, `filters`, `vars`, and practical examples.

<picture><source media="(prefers-color-scheme: dark) and (max-width: 639px)" srcset="assets/readme/structure-narrow-dark-en.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/readme/structure-wide-dark-en.svg"><source media="(max-width: 639px)" srcset="assets/readme/structure-narrow-light-en.svg"><img alt="Site structure diagram" src="assets/readme/structure-wide-light-en.svg" width="100%"></picture>

<h2><a id="features"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/heading-features-dark-en.svg"><img alt="Features" src="assets/readme/heading-features-light-en.svg" width="100%"></picture></h2>

- **Comprehensive `_quarto.yml` reference** — the guides explain all keys with examples ([reference](guide/reference/basics.qmd))
- **Practical configuration examples** — you can copy templates for academic papers, blogs, and Reveal.js slides
- **HTML output** — GitHub Actions builds the site and deploys it to GitHub Pages automatically
- **Searchable navigation** — the sidebar and search take you to the right page quickly
- **Advanced guide** — the Docker Sandboxes chapter shows you how to render with pinned versions without touching your host, with every command verified ([advanced](guide/advanced/docker-sandboxes.qmd))

<h2><a id="contents"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/heading-contents-dark-en.svg"><img alt="Contents" src="assets/readme/heading-contents-light-en.svg" width="100%"></picture></h2>

| File | Description |
|------|-------------|
| `index.qmd` | Top page (LP) |
| `guide/basics.qmd` | Basics and initial setup |
| `guide/yaml-examples.qmd` | YAML examples |
| `guide/yaml-templates.qmd` | `_quarto.yml` templates |
| `guide/execution.qmd` | Code execution and dynamic content |
| `guide/structure.qmd` | Structure and multi-format workflows |
| `guide/notation.qmd` | Quarto Markdown notation guide |
| `guide/reference/` | Detailed `_quarto.yml` reference (3 pages) |
| `guide/advanced/docker-sandboxes.qmd` | Advanced: Using Quarto in Docker Sandboxes |
| `guide/advanced/monty.qmd` | Advanced: Running Python safely with Monty |
| `guide/advanced/q2-commands.qmd` | Advanced: q2 command handbook |
| `examples/signin.qmd` | Sign-in form demo |
| `_quarto.yml` | Main project configuration |
| `themes/site.css` / `themes/lp.css` | Site-wide theme / LP-only theme (following quarto-plus) |
| `assets/images/` | Image assets |
| `.github/workflows/static.yml` | GitHub Actions workflow (Pages deployment) |

<h2><a id="usage"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/heading-usage-dark-en.svg"><img alt="Usage" src="assets/readme/heading-usage-light-en.svg" width="100%"></picture></h2>

Install Quarto 1.11.10 first (CI pins the same version). Pages with code chunks also use R and Python.

```bash
# Preview locally
quarto preview

# Render all files
quarto render

# Output goes to ./_site/
```

Read the [reference pages](guide/reference/basics.qmd) for every `_quarto.yml` key.

<h2><a id="license"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/heading-license-dark-en.svg"><img alt="License" src="assets/readme/heading-license-light-en.svg" width="100%"></picture></h2>

MIT License — see the [LICENSE](LICENSE) for details.
