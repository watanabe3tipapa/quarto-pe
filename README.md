<!-- badges -->
[![License](https://img.shields.io/github/license/watanabe3tipapa/quarto-pe.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/watanabe3tipapa/quarto-pe.svg)](https://github.com/watanabe3tipapa/quarto-pe/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/watanabe3tipapa/quarto-pe/main.svg)](https://github.com/watanabe3tipapa/quarto-pe/commits/main)
[![Maintenance](https://img.shields.io/badge/Maintenance-Active-brightgreen.svg)](https://github.com/watanabe3tipapa/quarto-pe)
[![Changelog](https://img.shields.io/badge/Changelog-Keep%20a%20Changelog-green.svg)](CHANGELOG.md)
[![Version](https://img.shields.io/badge/version-v0.0.11-212529)](CHANGELOG.md)
[![Quarto](https://img.shields.io/badge/Quarto-1.11.10-2780e3?logo=quarto&logoColor=white)](https://quarto.org)
[![Build and Deploy Quarto Site](https://github.com/watanabe3tipapa/quarto-pe/actions/workflows/static.yml/badge.svg)](https://github.com/watanabe3tipapa/quarto-pe/actions/workflows/static.yml)

<picture><source media="(prefers-color-scheme: dark) and (max-width: 639px)" srcset="assets/readme/banner-narrow-dark.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/readme/banner-wide-dark.svg"><source media="(max-width: 639px)" srcset="assets/readme/banner-narrow-light.svg"><img alt="quarto-pe — Quarto の設定と記法を、ひとつの備忘録に。" src="assets/readme/banner-wide-light.svg" width="100%"></picture>

[日本語](README.md) | [English](README_en.md)

# quarto-pe

**Quarto の `_quarto.yml` 記法**と **Quarto Markdown 構文**をまとめる個人備忘録プロジェクトです。

`project` / `format` / `defaults` / `book` / `website` / `filters` / `vars` など、Quarto プロジェクト設定のチートシート兼リファレンスとして使います。

<picture><source media="(prefers-color-scheme: dark) and (max-width: 639px)" srcset="assets/readme/structure-narrow-dark.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/readme/structure-wide-dark.svg"><source media="(max-width: 639px)" srcset="assets/readme/structure-narrow-light.svg"><img alt="サイト構成図" src="assets/readme/structure-wide-light.svg" width="100%"></picture>

<h2><a id="features"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/heading-features-dark.svg"><img alt="特徴" src="assets/readme/heading-features-light.svg" width="100%"></picture></h2>

- **`_quarto.yml` 網羅的リファレンス** — 全キーを実例付きで解説します（[詳細解説](guide/reference/basics.qmd)）
- **実践的な設定例** — 学術論文、Blog、Reveal.js スライドのテンプレートを用意します
- **HTML 出力** — GitHub Actions が自動でビルドし、GitHub Pages へデプロイします
- **検索付きナビゲーション** — サイドバーと検索で、目的のページへすぐ移動します
- **応用編ガイド** — Docker Sandboxesで、ホストを汚さず固定バージョンのままレンダリングする手順を検証付きで解説します（[応用編](guide/advanced/docker-sandboxes.qmd)）

<h2><a id="contents"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/heading-contents-dark.svg"><img alt="コンテンツ一覧" src="assets/readme/heading-contents-light.svg" width="100%"></picture></h2>

| ファイル | 説明 |
|----------|------|
| `index.qmd` | トップページ（LP） |
| `guide/basics.qmd` | 基本のキと初期設定 |
| `guide/yaml-examples.qmd` | YAML 事例集 |
| `guide/yaml-templates.qmd` | `_quarto.yml` テンプレート集 |
| `guide/execution.qmd` | コード実行と動的コンテンツ |
| `guide/structure.qmd` | 構造化と多形式連携 |
| `guide/notation.qmd` | Quarto Markdown 記法ガイド |
| `guide/reference/` | `_quarto.yml` 詳細解説（全3ページ） |
| `guide/advanced/docker-sandboxes.qmd` | 応用編：Docker SandboxesでQuartoを使う |
| `guide/advanced/monty.qmd` | 応用編：Montyで安全にPythonを動かす |
| `guide/advanced/q2-commands.qmd` | 応用編：q2コマンド・ハンドブック |
| `examples/signin.qmd` | サインインフォームデモ |
| `_quarto.yml` | プロジェクトメイン設定 |
| `themes/site.css` / `themes/lp.css` | サイト共通テーマ / LP専用テーマ（quarto-plus に倣います） |
| `assets/images/` | 画像ファイル |
| `.github/workflows/static.yml` | GitHub Actions ワークフロー（Pages公開） |

<h2><a id="usage"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/heading-usage-dark.svg"><img alt="使い方" src="assets/readme/heading-usage-light.svg" width="100%"></picture></h2>

事前に Quarto 1.11.10（CIと同じ固定版）をインストールします。コードチャンクを含むページでは R と Python も使います。

```bash
# ローカルでプレビュー
quarto preview

# 全ファイルをレンダリング
quarto render

# 出力先: ./_site/
```

`_quarto.yml` の全キーは [詳細解説](guide/reference/basics.qmd) で確認します。

<h2><a id="license"></a><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/heading-license-dark.svg"><img alt="ライセンス" src="assets/readme/heading-license-light.svg" width="100%"></picture></h2>

MITライセンス — 詳細は [LICENSE](LICENSE) を参照してください。
