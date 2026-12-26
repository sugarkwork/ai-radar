---
name: "OpenLIT"
genre: "eval"
url: "https://github.com/openlit/openlit"
repo: "openlit/openlit"
license: "Apache-2.0"
stars: 3187
language: "TypeScript"
created: "2024-01-23"
updated: "2026-12-26"
forks: 548
open_issues: 156
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 367045
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136742562962485277"]
fetched_at: "2026-12-26T15:13:14.491308+00:00"
---

# OpenLIT

## 出来ること

- READMEでは、OpenTelemetryベースのAIエージェント・LLMトレース、評価、実行時ガードレール、プロンプト・コンテキスト管理、コスト・GPU監視を案内している。LLM呼び出し、ツール呼び出し、検索、エージェントの各ステップなどをトレースし、評価やコスト・遅延の確認に使うとしている。これらはREADMEの機能説明であり、独立した実測結果ではない。

## 目的・背景

- エージェントの失敗原因を調査し、実行ハーネスの改善につなげるための観測・評価基盤として紹介されている。READMEは、モデルに加えてツール、コンテキスト、プロンプト、メモリなどを含むハーネスを観測・評価する方針を説明している。

## 依存関係

- READMEのクイックスタートではDocker ComposeでOpenLITを起動し、アプリ側にPythonまたはTypeScriptのSDKを導入する。Pythonの例は `pip install openlit`、TypeScriptの例は `npm install openlit`。対応するインフラやフレームワークの詳細な依存条件は、ここに提供されたREADME抜粋だけでは確認できない。

## 実行条件

- READMEにある最短手順は、リポジトリをcloneして `docker compose up -d` を実行し、PythonまたはTypeScript SDKでアプリを計測、OTLPエンドポイントを設定する流れ。OS、Dockerの最低バージョン、対応ランタイムの詳細条件は提供されたREADME抜粋に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/openlit/openlit.git` を実行してリポジトリへ移動する。2. `docker compose up -d` で起動する。3. Pythonなら `pip install openlit`、TypeScriptなら `npm install openlit` でSDKを導入する。4. アプリでSDKを初期化し、OTLPエンドポイントを設定してテレメトリを送る。

## 変更履歴

- 2026-12-26: 初回登録
