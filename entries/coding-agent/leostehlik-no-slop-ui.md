---
name: "no-slop-ui"
genre: "coding-agent"
url: "https://github.com/LeoStehlik/no-slop-ui"
repo: "LeoStehlik/no-slop-ui"
license: "MIT"
stars: 332
language: "Python"
created: "2026-03-30"
updated: "2026-12-24"
forks: 19
open_issues: 0
commits_30d: 24
commit_cadence: "daily"
commits_90d: 32
size_kb: 2245
archived: false
flags: ["unverified"]
risk_notes: "README記載の導入・レビュー方法や対応範囲は独立検証していない。READMEにない実行条件や依存関係は不明。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2136337603599200563"]
fetched_at: "2026-12-25T18:47:46.544937+00:00"
---

# no-slop-ui

## 出来ること

- フロントエンド画面の設計ルールとレビュー用チェックリストをエージェントに与え、ダッシュボード、フォーム、テーブルなどのUIを確認するためのスキル。画面の主な利用目的、スマートフォン・タブレット・デスクトップ幅での表示、欠けた状態や装飾の過剰さを点検し、最小限の修正案とPASS／REVISE／ESCALATE判定を根拠付きで示すよう促す。React、Next.js、Vue、Svelte、Tailwind、shadcn/ui、HTML/CSSなどに使えるとREADMEは説明している。

## 目的・背景

- 生成されたUIにありがちな装飾や汎用的なレイアウトを避け、利用者の作業に沿った画面を設計・レビューするためのルールセット。コンポーネントライブラリではなく、既存プロダクトの画面やデザインシステムを踏まえた判断を促す。

## 依存関係

- スキル導入にはskills.sh経由の場合Node.js 22.20以降が必要とREADMEに記載。個別のエージェントや導入方法に必要な他の依存関係はREADMEで確認できない。

## 実行条件

- README記載の導入先はCodex、Claude Code、OpenClaw、Cursorなど。skills.sh経由では対象プロジェクト内で `npx skills@1.10.1 add https://github.com/LeoStehlik/no-slop-ui --skill no-slop-ui` を実行する。OpenClaw向けのコマンドも記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリの `SKILL.md` と `references/` を確認する。2. skills.shを使う場合はNode.js 22.20以降を用意し、対象プロジェクトでREADME記載のnpxコマンドを実行する。3. レビュー対象画面とチェックリストをエージェントに渡し、画面幅ごとの問題、欠けた状態、装飾上の問題を根拠付きで確認させる。

## 変更履歴

- 2026-12-25: 初回登録
