---
name: "AI Panel"
genre: "model-serving"
url: "https://github.com/ai-dashboad/ai-panel"
repo: "ai-dashboad/ai-panel"
license: "MIT"
language: "Go"
stars: 58
forks: 16
open_issues: 1
size_kb: 170658
created: "2026-01-16"
updated: "2026-12-19"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/charlieonai/status/2134357749639074017"]
fetched_at: "2026-12-21T18:01:03.977722+00:00"
---

# AI Panel

## 出来ること

- 公式READMEは、OpenAI互換およびAnthropic互換のAPIエンドポイント、上流プロバイダーのキー管理、顧客別APIキー・プリペイド残高・利用制限、利用量計測を説明しています。上流キーの切替や課金処理などの動作はREADMEの説明に基づくもので、ここでは独立に検証していません。

## 目的・背景

- READMEでは、顧客ごとのキー、残高、請求を管理するセルフホスト型AI APIゲートウェイとして紹介されています。企業内の部門・従業員別キー管理や、外部顧客向けのゲートウェイ利用にも触れています。

## 依存関係

- READMEに記載された構成は、Go（Kratos）製バックエンドとReact + Ant Designのコンソールです。SQLiteが既定で、PostgreSQLは任意とされています。Docker Composeの追加プロファイルとしてMySQL/PostgreSQLとRedisへの言及があります。

## 実行条件

- READMEにはDockerイメージ、Docker Compose、Linux VPS向けインストーラー、オフラインバンドル、ローカル開発の手順があります。Compose手順では.envを作成してJWT_SECRET（32ランダムバイト以上）とAI_PANEL_ADMIN_PASSWORDを設定します。Linux VPS向け手順はDockerを利用します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDocker Compose手順：リポジトリをcloneし、`cd ai-panel`、`cp .env.example .env`を実行して.envのJWT_SECRET（32ランダムバイト以上）とAI_PANEL_ADMIN_PASSWORDを設定し、`docker compose -f docker-compose.prod.yml up -d --build`を実行します。その後、Providersで上流キーを追加し、Users & Quotaで顧客・残高・料金率を設定、API Keysでキーを作成してゲートウェイを呼び出す手順が示されています。

## 変更履歴

- 2026-12-22: 初回登録
