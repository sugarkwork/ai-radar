---
name: "Laminar"
genre: "eval"
url: "https://github.com/lmnr-ai/lmnr"
repo: "lmnr-ai/lmnr"
license: "Apache-2.0"
stars: 3615
language: "TypeScript"
created: "2024-08-29"
updated: "2026-12-29"
forks: 276
open_issues: 239
commits_30d: 48
commit_cadence: "daily"
commits_90d: 100
size_kb: 557330
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/hsianghui/status/2138293065639182556"]
fetched_at: "2026-12-30T22:07:06.646412+00:00"
---

# Laminar

## 出来ること

- AIエージェントのトレース、追跡したい挙動を平易な英語で記述するSignals、ローカルまたはCI/CDでの評価実行、評価結果の可視化、MCP/CLIを介したトレース・スパン・メトリクス・イベントのSQL照会を提供するとREADMEに記載。対応SDKの例としてVercel AI SDK、Browser Use、Stagehand、LangChain、OpenAI、Anthropic、Geminiが挙げられている。

## 目的・背景

- エージェントの実行状況を観測し、指定した挙動の検知や評価、トレースを使った調査・デバッグを行うための基盤として説明されている。20倍のトレース圧縮などの性能記述はREADME作者の主張で、ここでは独立実測として扱っていない。

## 依存関係

- セルフホストの最短起動手順はDocker Composeを使用する。フロントエンドAI機能とサーバー側AIワーカーを使う場合はLLMプロバイダー設定が必要で、READMEにはGemini、OpenAI互換、AWS Bedrock、Azure AI Foundryの設定例がある。

## 実行条件

- READMEはローカルでのセルフホストにDocker Composeを案内し、UIへブラウザーからアクセスする手順を示す。SDK側にはbaseUrlと適切なポートの設定が必要。READMEに記載されたCompose構成の完全なOS要件や必要リソースは、この抜粋からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドは `git clone https://github.com/lmnr-ai/lmnr`、`cd lmnr`、`docker compose up -d`。本番環境については管理プラットフォームまたは `docker compose -f docker-compose-full.yml up -d` を推奨している。

## 変更履歴

- 2026-12-30: 初回登録
