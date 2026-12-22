---
name: "interior.dev"
genre: "mcp-server"
url: "https://github.com/ddoemonn/interior"
repo: "ddoemonn/interior"
license: "MIT"
stars: 1304
language: "TypeScript"
created: "2026-07-30"
updated: "2026-12-21"
forks: 63
open_issues: 4
commits_30d: 26
commit_cadence: "daily"
commits_90d: 34
size_kb: 1965
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2135239681390592237"]
fetched_at: "2026-12-22T17:40:59.998475+00:00"
---

# interior.dev

## 出来ること

- React向けのマイクロインタラクション部品を提供する。READMEによると、各部品は動作を担うheadless hookと、hookを使ったスタイル付きコンポーネントで構成され、スタイル付き部分は置き換えられる。Claude Code、Codex、Cursor、VS Code向けの利用案内もある。動作や使い勝手に関する説明はREADME上の作者の説明であり、独立した実測ではない。

## 目的・背景

- クリック後の短い時間に起きる、ラベル変更時のサイズ変化、読み込み時のリストの跳ね、フォーカスを失った際に止まるドラッグなどの細部を扱うことを掲げている。状態ごとの空間確保、キーボード操作、prefers-reduced-motionへの対応もREADMEが説明する設計方針。

## 依存関係

- READMEに記載された依存関係はmotion。配布形態はパッケージではなく、components/interior/内の各ファイルをプロジェクトへコピーする方式。

## 実行条件

- ドキュメントをローカル実行する手順としてbun install、bun run devが示されている。READMEは必要なBunのバージョンや対応OSを明記していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `claude mcp add --transport http interior https://www.interior.dev/api/mcp` を実行する。READMEは無料・キー不要と説明している。各コンポーネントはcomponents/interior/から必要なファイルをプロジェクトへコピーして使う。

## 変更履歴

- 2026-12-22: 初回登録
