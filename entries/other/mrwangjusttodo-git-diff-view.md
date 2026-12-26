---
name: "Git Diff View"
genre: "other"
url: "https://github.com/MrWangJustToDo/git-diff-view"
repo: "MrWangJustToDo/git-diff-view"
stars: 744
forks: 49
open_issues: 13
size_kb: 7769
language: "TypeScript"
created: "2024-01-15"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 48
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136417633658642618"]
fetched_at: "2026-12-26T00:01:46.247733+00:00"
---

# Git Diff View

## 出来ること

- Git差分またはファイル比較を、左右分割・統合表示で描画するUIライブラリ。READMEではReact、Vue、Solid、Svelte、Lynx、CLI向けのパッケージを案内し、Lowlight、Shiki、Lezerによる構文ハイライト、テーマ、行折り返し、カスタムウィジェットなどを説明している。

## 目的・背景

- コードの変更箇所をアプリ内やターミナルで見せるための差分ビューを提供する。投稿ではAIチャット画面の変更行表示用ライブラリとして紹介されている。

## 依存関係

- 利用するUIフレームワークに応じて `@git-diff-view/react`、`@git-diff-view/vue`、`@git-diff-view/solid`、`@git-diff-view/svelte`、`@git-diff-view/lynx` などを導入する。READMEにはCLI用の `@git-diff-view/cli` も記載。構文ハイライトにはLowlight、Shiki、Lezerの選択肢がある。

## 実行条件

- READMEにReactのTSX利用例と、Vue・Solid・Svelte・Lynxの例へのリンクがある。CLI版はInkを使うターミナル向け。各環境の詳細なバージョン要件は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactの場合は `pnpm add @git-diff-view/react` を実行し、`@git-diff-view/react/styles/diff-view.css` を読み込む。`DiffView` に `oldFile`、`newFile`、`hunks` を含む `data` を渡し、`diffViewMode` に `DiffModeEnum.Split` などを指定して表示する。

## 変更履歴

- 2026-12-26: 初回登録
