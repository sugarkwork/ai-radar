---
name: "copy-any-ui"
genre: "coding-agent"
url: "https://github.com/poyrazavsever/copy-any-ui"
repo: "poyrazavsever/copy-any-ui"
license: "MIT"
stars: 31
language: "Rust"
created: "2026-12-18"
updated: "2026-12-23"
forks: 1
open_issues: 16
commits_30d: 72
commit_cadence: "daily"
commits_90d: 72
size_kb: 92176
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「4つのSkills」「110種の動效」と `npx skills add poyrazavsever/copy-any-ui` は、確認したREADMEでは説明されていない。READMEには130ブロック、90テーマ、各ブロックに動きがあるとの記述があるが、動效数やSkillsの構成は確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CY160909/status/2136092355149127686"]
fetched_at: "2026-12-24T19:19:53.512772+00:00"
---

# copy-any-ui

## 出来ること

- 公式READMEによると、130個のWebサイト用ブロック（ランディングページ30、ヒーロー20、セクション80）と90個のテーマを提供する。`npx copy-any-ui add <名前>` でページやセクションを追加し、`npx copy-any-ui apply <テーマ>` でUIキットにテーマを適用する。ブロックはNext.jsではコードと画像を配置し、その他のプロジェクトではエージェントが再構築するためのソース、画像、`AGENT.md`を出力する。

## 目的・背景

- デザインを既存アプリに適用したり、ランディングページ全体をプロジェクトに追加したりするためのツール。READMEは、ブロックの追加とテーマ適用の2つの用途を案内している。

## 依存関係

- READMEではRust製のプログラムと説明されている。`npx`、`pnpm dlx`、`yarn dlx`、`bunx`で実行する方法、npmでのグローバルインストール、Rustによるビルド方法が記載されている。READMEはブロックがReactコンポーネント、CSS Modules、`next/font`を使うと説明している。

## 実行条件

- READMEでは、Next.jsプロジェクトではブロックをそのまま利用できると説明している。その他のフレームワークでは、Claude Code、Cursor、Codexなどのコーディングエージェントに`AGENT.md`を読ませて再構築する手順を案内している。Node.jsを使わない場合は、GitHub ReleasesからOS向けプログラムを取得するか、Rustでビルドする方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、ランディングページを追加するには `npx copy-any-ui add law`、テーマを適用するには `npx copy-any-ui apply harbor` を実行する。ブロック一覧は `npx copy-any-ui add --list` で確認できる。

## 変更履歴

- 2026-12-24: 初回登録
