<!-- badges -->
[![License](https://img.shields.io/github/license/watanabe3tipapa/quarto-pe.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/watanabe3tipapa/quarto-pe.svg)](https://github.com/watanabe3tipapa/quarto-pe/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/watanabe3tipapa/quarto-pe/main.svg)](https://github.com/watanabe3tipapa/quarto-pe/commits/main)
[![Maintenance](https://img.shields.io/badge/Maintenance-Active-brightgreen.svg)](https://github.com/watanabe3tipapa/quarto-pe)
[![Changelog](https://img.shields.io/badge/Changelog-Keep%20a%20Changelog-green.svg)](CHANGELOG.md)

[日本語](README.md) | [English](README_en.md)

# quarto-pe

**Quarto の `_quarto.yml` 記法**と **Quarto Markdown 構文**をまとめる個人備忘録プロジェクトです。

`project` / `format` / `defaults` / `book` / `website` / `filters` / `vars` など、Quarto プロジェクト設定のチートシート兼リファレンスとして使います。

## 特徴

- **`_quarto.yml` 網羅的リファレンス** — 全キーを実例付きで解説します（[詳細解説](guide/reference/basics.qmd)）
- **実践的な設定例** — 学術論文、Blog、Reveal.js スライドのテンプレートを用意します
- **HTML 出力** — GitHub Actions が自動でビルドし、GitHub Pages へデプロイします
- **検索付きナビゲーション** — サイドバーと検索で、目的のページへすぐ移動します

## コンテンツ一覧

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
| `examples/signin.qmd` | サインインフォームデモ |
| `_quarto.yml` | プロジェクトメイン設定 |
| `themes/site.css` / `themes/lp.css` | サイト共通テーマ / LP専用テーマ（quarto-plus に倣います） |

## 使い方

```bash
# ローカルでプレビュー
quarto preview

# 全ファイルをレンダリング
quarto render

# 出力先: ./_site/
```

`_quarto.yml` の詳細リファレンスは [詳細解説](guide/reference/basics.qmd) を参照してください。

## ライセンス

MITライセンス — 詳細は [LICENSE](LICENSE) ファイルを参照してください。

## 連絡先

GitHub: [https://github.com/watanabe3tipapa/quarto-pe](https://github.com/watanabe3tipapa/quarto-pe)
