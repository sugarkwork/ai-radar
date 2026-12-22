---
name: "OpenWork"
genre: "coding-agent"
url: "https://github.com/different-ai/openwork"
repo: "different-ai/openwork"
license: "unknown"
stars: 24842
language: "TypeScript"
created: "2026-01-14"
updated: "2026-12-21"
forks: 2557
open_issues: 477
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 576724
archived: false
flags: ["unverified"]
risk_notes: "エンドユーザー向けデスクトップアプリの詳細な実行要件はREADMEに記載されていない。ライセンスはリポジトリ内で分かれており、ee/外はMIT、ee/内はOpenWork EE License。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134326197568045559"]
fetched_at: "2026-12-21T17:54:48.093459+00:00"
---

# OpenWork

## 出来ること

- READMEでは、OpenWorkをOpenCodeを基盤とするデスクトップアプリと説明し、macOS・Windows・Linuxに対応するとしている。利用者が持ち込むAPIキー、ChatGPTサインイン、OpenAI互換サーバーでモデルを接続できると記載。チームでスキルやMCPサーバーを共有する機能も説明されている。これらはREADME上の機能説明で、独立実測ではない。

## 目的・背景

- READMEはClaude CoworkやCodexに代わる無料・オープンソースの選択肢として紹介し、AIエージェントが利用者自身のファイルを扱うデスクトップ作業環境を掲げている。組織向けにはOpenWork Denによるアクセス管理、ポリシー設定、共有機能を説明している。

## 依存関係

- 開発用の初回起動手順ではNode 24とpnpm 11を前提としている。READMEには、利用者向けデスクトップアプリの依存関係一覧は記載されていない。

## 実行条件

- README記載の開発者向け手順では、Node 24を使い、corepackを有効化してpnpm 11を利用する。エンドユーザー向けアプリの詳細な実行要件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発用の手順: `git clone https://github.com/different-ai/openwork.git`、`cd openwork`、`corepack enable`、`pnpm install`、`pnpm dev`。READMEでは最後のコマンドでElectronデスクトップアプリをホットリロード付きで起動すると説明している。既存のCodexからMCPを使う例として、`codex mcp add openwork --url https://api.openworklabs.com/mcp/agent` も掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
