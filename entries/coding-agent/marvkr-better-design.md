---
name: "Better Design"
genre: "coding-agent"
url: "https://github.com/marvkr/better-design"
repo: "marvkr/better-design"
license: "MIT"
stars: 658
language: "TypeScript"
created: "2026-05-05"
updated: "2026-12-09"
forks: 41
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 5
size_kb: 15995
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・対応クライアント・セットアップ手順は独立検証していない。無料キーの作成条件、アカウント要件、利用上限はREADMEに詳述されていない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138882772701708609"]
fetched_at: "2027-01-01T18:30:44.919260+00:00"
---

# Better Design

## 出来ること

- MCP経由で、製品説明に合うデザインシステムの検索、そのデザイントークンとコンポーネントコードの取得、階層・余白・タイポグラフィ・動きなどの設計原則、UXフロー・フォーム・ナビゲーションなどの原則、アイコン検索、アクセシビリティとビジュアルデザインのレビュー規則をエージェントに提供するとREADMEに記載されている。対応クライアントとしてCodex、Claude Code、Cursor、VS Code、Devin、Antigravityなどが挙げられている。

## 目的・背景

- コーディングエージェントがUIを作成する際に不足しがちなデザインシステムやUI/UX指針を与え、生成したUIコードをレビューできるようにすることを目的としている（READMEの説明）。

## 依存関係

- READMEのインストール手順は`npx skills add marvkr/better-design --skill better-design`と`npx better-design`。セットアップ後にエージェントの再起動が必要とされる。コンポーネントやレジストリのソースを変更する開発手順ではNode.jsスクリプトとBunを使用する。

## 実行条件

- READMEはCodex、Claude Code、Cursor、VS Code、Devin、AntigravityなどのMCPクライアントでの利用を案内している。利用にアカウントが必要か、無料キーの具体的な発行条件や利用上限はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクト内で`npx skills add marvkr/better-design --skill better-design`を実行し、続けて`npx better-design`を実行する。セットアップ後にエージェントを再起動する。問題が起きた場合の診断コマンドとして`npx better-design doctor`が記載されている。

## 変更履歴

- 2027-01-01: 初回登録
