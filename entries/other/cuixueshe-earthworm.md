---
name: "Earthworm"
genre: "other"
url: "https://github.com/cuixueshe/earthworm"
repo: "cuixueshe/earthworm"
license: "AGPL-3.0"
stars: 11378
language: "TypeScript"
created: "2024-01-11"
updated: "2026-11-30"
forks: 1383
open_issues: 9
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 217561
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123694334302175540"]
fetched_at: "2026-12-25T16:37:59.843738+00:00"
---

# Earthworm

## 出来ること

- 英文を文単位でタイピングし、ディクテーション形式で練習するオープンソースの英語学習Webアプリ。READMEは、単語単位ではなく文全体を入力する練習を中心機能として説明している。

## 目的・背景

- 作者は、個々の単語を認識できても英文を組み立てて出力するのが難しい学習者向けのプロトタイプとして紹介している。学習効果は作者の説明であり、独立した検証結果はREADMEに示されていない。

## 依存関係

- README記載の起動要件は pnpm 8以上、Node.js 20以上、Postgres 14以上、Redis 5以上、Docker。

## 実行条件

- セルフホストする場合、依存関係を導入し、APIとクライアントの.envを設定する。Logtoの初期データを.volumes/に展開し、Docker Composeのサービスを起動後、pnpm db:init、初回のみ pnpm db:upload、pnpm dev:serve、pnpm dev:client の順に実行する手順がREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、pnpm install、APIとクライアントの環境設定、Logtoデータの展開、Docker Composeの起動、pnpm db:init、初回のみ pnpm db:upload を行い、pnpm dev:serve と pnpm dev:client でバックエンドとフロントエンドを起動する。

## 変更履歴

- 2026-12-25: 初回登録
