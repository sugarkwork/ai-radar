---
name: "Helicone"
genre: "prompt-other"
url: "https://github.com/Helicone/helicone"
repo: "Helicone/helicone"
license: "Apache-2.0"
stars: 6334
language: "TypeScript"
created: "2023-01-31"
updated: "2026-12-20"
forks: 730
open_issues: 222
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 10
size_kb: 779379
archived: false
flags: ["unverified"]
risk_notes: "月間無料枠10,000リクエスト、クレジットカード不要という条件はREADMEの記載。適用条件や確認時点での提供状況は、この資料だけでは独立に確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Karloeb0/status/2133325043530977472"]
fetched_at: "2026-12-25T23:32:37.153822+00:00"
---

# Helicone

## 出来ること

- READMEは、AI Gatewayによる複数モデルへのアクセス、リクエストの記録、トレースやセッションの確認、コスト・遅延などの指標分析、プレイグラウンドでのプロンプト試行、プロンプトのバージョン管理を機能として説明している。

## 目的・背景

- LLMアプリケーションの観測・デバッグ、コストや遅延の把握、プロンプトの管理を行うためのAI GatewayおよびLLM Observability PlatformとしてREADMEで紹介されている。

## 依存関係

- セルフホスト構成として、Web（NextJS）、Worker（Cloudflare Workers）、Jawn（Express + Tsoa）、Supabase、ClickHouse、MinioがREADMEに記載されている。

## 実行条件

- READMEのセルフホスト手順はDocker Composeを案内し、リポジトリをcloneしてdockerディレクトリで.env.exampleを.envにコピーし、helicone-compose.sh helicone upを実行する例を示している。手動デプロイは推奨されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、サインアップしてAPIキーを用意し、OpenAIクライアントのbaseURLをhttps://ai-gateway.helicone.aiに設定してAPIキーを指定する。例のモデル名はgpt-4o-mini。実際の登録やAPI呼び出しは行っていない。

## 変更履歴

- 2026-12-25: 初回登録
