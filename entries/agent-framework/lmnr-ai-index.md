---
name: "Index"
genre: "agent-framework"
url: "https://github.com/lmnr-ai/index"
flags: ["unverified"]
risk_notes: "元投稿のWebVoyager精度92%は添付READMEに根拠がなく、評価条件も不明。実機動作は未検証。リポジトリはアーカイブ済み。"
repo: "lmnr-ai/index"
stars: 2440
forks: 188
open_issues: 6
size_kb: 2503
language: "Python"
created: "2024-11-30"
updated: "2025-06-09"
archived: true
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Manorgw/status/2133455654048432330"]
fetched_at: "2026-12-25T06:00:55.785995+00:00"
---

# Index

## 出来ること

- READMEによると、画像を扱える推論LLMでWeb操作を行い、Pydanticスキーマによる構造化出力に対応する。CLIにはブラウザー状態の保持と人への操作引き継ぎがあり、個人のChromeを指定して既存ログイン状態を利用できる。Laminarのトレースを初期化すると操作とブラウザー録画を同期して確認できる。

## 目的・背景

- Web上の複数の操作や情報抽出を自然言語で指示するためのエージェント。READMEにはGoogle Sheetsへの書き込みを含む指示例と、ニュース記事を抽出して要約する例がある。Gemini 2.5 Pro、Claude 3.7 Sonnet、OpenAI o4-mini、Gemini 2.5 Flashを掲載している。

## 依存関係

- ローカルの手順では lmnr-index、lmnr[all]、PlaywrightのChromiumを使用する。Python例ではPydanticとLaminarを利用する。使用するモデルのAPIキーを設定し、録画・トレースにはLaminarプロジェクトのAPIキーを使用する。

## 実行条件

- READMEのCLI例は index run。個人のChromeを使用する場合は index run --local-chrome。API経由ではLaminarのプロジェクトAPIキーが必要。OSの対応範囲、Pythonの最低バージョン、自然言語としての日本語対応は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は pip install lmnr-index 'lmnr[all]'、続いて playwright install chromium を実行する。プロジェクト直下の .env に利用するモデルのAPIキーを設定し、index run を起動する。必要に応じて LMNR_PROJECT_API_KEY を設定する。

## 変更履歴

- 2026-12-25: 初回登録
