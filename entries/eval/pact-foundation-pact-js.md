---
name: "Pact JS"
genre: "eval"
url: "https://github.com/pact-foundation/pact-js"
license: "unknown"
repo: "pact-foundation/pact-js"
stars: 1829
forks: 370
open_issues: 109
size_kb: 44162
language: "TypeScript"
created: "2016-06-03"
updated: "2026-12-24"
archived: false
commits_30d: 58
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136122980727935039"]
fetched_at: "2026-12-25T05:27:30.797451+00:00"
---

# Pact JS

## 出来ること

- PactV3とMatchersV3でAPIの期待するリクエストとレスポンスを定義し、モックサーバーを使ってクライアントをテストする。Verifierは契約ファイルに対してプロバイダーを検証する。READMEはHTTP/REST、イベント駆動システム、Pact Brokerとの連携を紹介している。

## 目的・背景

- コンシューマーがAPIへの期待を契約として共有し、プロバイダー側で互換性を確認する。作者は統合テストの負担軽減を利点として挙げている。実際の効果は構成やテスト範囲に依存する。

## 依存関係

- パッケージは @pact-foundation/pact。READMEの例ではaxiosとchaiも使用する。v11以下ではnpmのignore-scriptsを無効にし、ネイティブ拡張のビルド用ツールチェーンを用意する。v12以降は事前ビルド済みと記載されている。

## 実行条件

- READMEによるとv12以降はNode 16以上。インストール時の匿名テレメトリーはPACT_DO_NOT_TRACK=1で無効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install --save-dev @pact-foundation/pact で導入する。PactV3でconsumer、provider、契約出力先を設定し、given、uponReceiving、withRequest、willRespondWithで期待を定義する。executeTest内でクライアントをmockserver.urlに接続して応答を検証する。生成した契約をVerifierでプロバイダーに対して検証する。付属例はexamples/httpでnpm install後にnpm run testを実行する。

## 変更履歴

- 2026-12-25: 初回登録
