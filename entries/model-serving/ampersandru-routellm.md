---
name: "routeLLM"
genre: "model-serving"
url: "https://github.com/ampersandru/routeLLM"
repo: "ampersandru/routeLLM"
stars: 2
forks: 0
open_issues: 0
size_kb: 466
language: "Go"
created: "2026-12-21"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 25
commits_90d: 25
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2135663459131953494"]
fetched_at: "2026-12-23T22:03:45.458763+00:00"
---

# routeLLM

## 出来ること

- READMEによると、OpenAI・Anthropic互換プロキシ、仮想モデルとエイリアスによるルーティング、障害時の切り替え、優先順位付きルールとシミュレーターを提供する。GPU監視、利用統計、電力コスト推計、MCPエンドポイントも説明されている。AMD・IntelのGPUメトリクスは作者によると未検証。

## 目的・背景

- 各サービスが固定の仮想モデル名を使い、実際のモデルや推論先をゲートウェイ側で変更できるようにする。仮想モデルは順序付きのエイリアスを参照し、混雑や特定のエラー時に別の推論先へ切り替えるとREADMEは説明している。

## 依存関係

- READMEではGo製の単一バイナリ、埋め込みTypeScriptダッシュボード、pure-Go SQLite（modernc.org/sqlite）を使用すると説明している。Postgres、Redis、Dockerソケットは不要とされる。

## 実行条件

- ローカルGPU推論バックエンド向け。READMEのDockerビルド例はlinux/amd64を指定する。リモートGPU監視では同じイメージをHELPER=trueとGPUパススルーで起動すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `docker build --platform linux/amd64 --target runtime -t routellm:1.11.3 .` を実行する。READMEは起動・配備の詳細について docs/DEPLOYMENT.md を参照している。推論エンジンを設定し、routeLLMにエンドポイントとモデルを追加する。必要に応じてエイリアスを変更し、プロファイルを保存する。

## 変更履歴

- 2026-12-23: 初回登録
