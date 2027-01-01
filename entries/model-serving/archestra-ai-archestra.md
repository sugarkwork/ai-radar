---
name: "Archestra"
genre: "model-serving"
url: "https://github.com/archestra-ai/archestra"
repo: "archestra-ai/archestra"
license: "unknown"
stars: 4517
language: "TypeScript"
created: "2025-07-15"
updated: "2027-01-01"
forks: 1228
open_issues: 65
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1085192
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとDockerタグ latest は通常リリース候補を指します。本番環境では固定バージョンタグまたはHelm chartのバージョンを指定するよう案内されています。API由来のlicense値はunknownです。READMEのライセンス表記はAGPL 3.0 / Enterpriseですが、LICENSE本文は今回の資料に含まれていないため、適用条件は確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138783276601094191"]
fetched_at: "2027-01-01T12:31:33.330841+00:00"
---

# Archestra

## 出来ること

- 公式READMEでは、Anthropic、OpenAI、Azure、Bedrock、DeepSeekなどのプロバイダーに対応するLLMゲートウェイ、動的モデルルーティング、MCPゲートウェイ、エージェント実行環境、RAGナレッジベースなどを紹介しています。

## 目的・背景

- READMEはArchestraを、SSO・RBAC、サンドボックス化されたコード実行、ガードレール、OpenTelemetryトレース、Prometheusメトリクスを備えたSecure AI Platformと説明しています。これらはREADME上の製品説明で、独立した評価結果ではありません。

## 依存関係

- READMEのクイックスタートはDockerを使用し、コンテナにDockerソケットをマウントし、PostgreSQL用とアプリデータ用のボリュームを指定します。

## 実行条件

- README記載のクイックスタートではDockerイメージ archestra/platform:latest を取得してコンテナを起動します。READMEはlatestが通常リリース候補を指すと説明し、本番環境では固定バージョンタグまたはHelm chartのバージョンを指定するよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuickstartにあるコマンドで archestra/platform:latest を取得し、3000番ポートをlocalhostに公開して起動します。環境変数 ARCHESTRA_QUICKSTART=true、Dockerソケット、PostgreSQL用およびアプリデータ用ボリュームを指定します。

## 変更履歴

- 2027-01-01: 初回登録
