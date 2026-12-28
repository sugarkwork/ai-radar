---
name: "Weavon"
genre: "other"
url: "https://github.com/weavon/weavon"
repo: "weavon/weavon"
license: "Apache-2.0"
stars: 1436
language: "Rust"
created: "2026-11-09"
updated: "2026-12-28"
forks: 52
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 90809
archived: false
flags: ["unverified"]
risk_notes: "投稿のバージョン・数値は添付READMEの現行版情報と異なるため、掲載時はv0.2.0の主張として区別する。README抜粋は途中で切れており、環境別の実行条件や依存関係の詳細は確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ugo_ev/status/2130812990572347662"]
fetched_at: "2026-12-28T07:27:45.632117+00:00"
---

# Weavon

## 出来ること

- Markdown、Word、HTML、LaTeX、PDFなどの文書を相互変換するCLIツール。READMEはPandoc 3.15互換モード、TeX不要の組み込みPDFエンジン、RAG用チャンク抽出、MCP/HTTPサーバーなどを挙げている。

## 目的・背景

- READMEによると、Rust製の単一バイナリで文書変換と出版ワークフローを提供し、Pandoc互換モードと独自のネイティブ機能を備える。

## 依存関係

- READMEはRust製と記載。詳細な依存関係は添付README抜粋から確認できない。

## 実行条件

- README記載の最低Rustバージョンは1.88。対応OSや各配布物の実行条件は抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例：`weavon notes.md -s -o notes.html`、`weavon notes.md -o notes.docx`、`weavon notes.md -o notes.pdf`。PDF出力にはTeXのインストールが不要と説明されている。

## 変更履歴

- 2026-12-28: 初回登録
