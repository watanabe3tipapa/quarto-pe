<!-- badges -->
[![License](https://img.shields.io/github/license/watanabe3tipapa/quarto-pe.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/watanabe3tipapa/quarto-pe.svg)](https://github.com/watanabe3tipapa/quarto-pe/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/watanabe3tipapa/quarto-pe/main.svg)](https://github.com/watanabe3tipapa/quarto-pe/commits/main)
[![Maintenance](https://img.shields.io/badge/Maintenance-Active-brightgreen.svg)](https://github.com/watanabe3tipapa/quarto-pe)
[![Changelog](https://img.shields.io/badge/Changelog-Keep%20a%20Changelog-green.svg)](CHANGELOG.md)

[日本語](README.md) | [English](README_en.md)

# quarto-pe

This project collects **Quarto `_quarto.yml` notation** and **Quarto Markdown syntax** as a personal reference.

Use the guides as a cheat sheet for Quarto project configuration — covering `project`, `format`, `defaults`, `book`, `website`, `filters`, `vars`, and practical examples.

## Features

- **Comprehensive `_quarto.yml` reference** — the guides explain all keys with examples ([reference](guide/reference/basics.qmd))
- **Practical configuration examples** — you can copy templates for academic papers, blogs, and Reveal.js slides
- **HTML output** — GitHub Actions builds the site and deploys it to GitHub Pages automatically
- **Searchable navigation** — the sidebar and search take you to the right page quickly

## Contents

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
| `examples/signin.qmd` | Sign-in form demo |
| `_quarto.yml` | Main project configuration |
| `themes/site.css` / `themes/lp.css` | Site-wide theme / LP-only theme (following quarto-plus) |

## Usage

```bash
# Preview locally
quarto preview

# Render all files
quarto render

# Output goes to ./_site/
```

For the detailed `_quarto.yml` reference, read the [reference pages](guide/reference/basics.qmd).

## License

MIT License — see the [LICENSE](LICENSE) file for details.

## Contact

GitHub: [https://github.com/watanabe3tipapa/quarto-pe](https://github.com/watanabe3tipapa/quarto-pe)
