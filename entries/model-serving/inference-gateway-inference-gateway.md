---
name: "Inference Gateway"
genre: "model-serving"
url: "https://github.com/inference-gateway/inference-gateway"
flags: ["unverified"]
risk_notes: "Museとの接続手順や、各プロバイダーのAPIキー・料金などの利用条件は、確認したREADMEの範囲では不明。"
repo: "inference-gateway/inference-gateway"
stars: 212
forks: 46
open_issues: 0
size_kb: 6926
language: "Go"
created: "2025-01-08"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 57
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mnscz133680/status/2135772606582386718"]
fetched_at: "2026-12-24T04:20:56.829252+00:00"
---

# Inference Gateway

## 出来ること

- 公式READMEによると、複数のLLMプロバイダーへのリクエストを単一のOpenAI互換APIで中継する。対応機能として、プロバイダー横断のツール利用、ストリーミング、画像を含むマルチモーダル処理、MCP連携、ガードレール、メトリクス・OpenTelemetryなどを記載。READMEは対応プロバイダーとしてOpenAI、Anthropic、Google、DeepSeekなどを列挙している。

## 目的・背景

- 複数の言語モデルAPIへのアクセスと設定、リクエスト送信・応答取得を統一するためのプロキシサーバー。READMEは、クライアントからの要求を該当プロバイダーへ転送し、応答を返す構成を説明している。

## 依存関係

- 確認したREADMEの範囲では、必須依存関係の詳細は不明。

## 実行条件

- READMEはDockerおよびDocker Composeへの対応を記載している。必要な環境変数やプロバイダーごとの認証設定など、実運用条件の詳細は確認した範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 投稿者は、MuseがカスタムAPIに対応する場合、Inference GatewayのAPIアドレス、キー、モデル名を設定する流れを紹介している。このMuse接続手順は公式READMEで確認できていない。公式READMEは、ゲートウェイがモデル名からプロバイダーを推定する例と、URLの`?provider=openai`などで明示する方法を説明している。

## 変更履歴

- 2026-12-24: 初回登録
