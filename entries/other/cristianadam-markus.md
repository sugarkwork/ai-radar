---
name: "Markus"
genre: "other"
url: "https://github.com/cristianadam/markus"
flags: ["unverified"]
risk_notes: "READMEによればAI生成コードで、人間によるコードレビューは未実施。テストとメモリ安全性の検証結果は作者の報告。"
repo: "cristianadam/markus"
stars: 0
forks: 1
open_issues: 0
size_kb: 1507
language: "C++"
created: "2026-05-01"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133519105223176439"]
fetched_at: "2026-12-25T05:22:06.269584+00:00"
---

# Markus

## 出来ること

- MarkdownをHTMLに変換し、ASTの取得や独自レンダリングも行える。GFM拡張は表、自動リンク、取り消し線、タスクリスト、タグフィルター、LaTeX数式を個別に有効化できる。ストリーミングAPIは確定したブロックを順番に通知する。

## 目的・背景

- CommonMarkに基づくMarkdown処理を単一ヘッダーで組み込むためのライブラリ。GUI向けにASTブロックを逐次受け取る用途もREADMEで説明されている。

## 依存関係

- C++20標準ライブラリのみを使用。markus.hをインクルードし、追加のリンクは不要とされる。

## 実行条件

- C++20対応環境を使用する。ストリーミングでは未確定ブロックが保持される。ASTコールバックに渡されるDocumentの有効期間はコールバック内に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- markus.hをインクルードし、入力文字列をmarkus::MarkdownToHtml(markdown)に渡す。ASTが必要ならmarkus::Parseを使用する。逐次処理ではStreamingMarkdownParserにコールバックを設定し、Feedで入力を渡して最後にFlushを呼ぶ。

## 変更履歴

- 2026-12-25: 初回登録
