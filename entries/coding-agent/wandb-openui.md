---
name: "OpenUI"
genre: "coding-agent"
url: "https://github.com/wandb/openui"
repo: "wandb/openui"
flags: ["unverified"]
risk_notes: "利用者が入力・出力に使える自然言語の対応範囲は、添付READMEでは確認できません。"
stars: 22806
forks: 2072
open_issues: 90
size_kb: 25606
language: "TypeScript"
created: "2024-03-17"
updated: "2026-11-05"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RoundtableSpace/status/2120550871121658151"]
fetched_at: "2026-12-03T18:19:14.620470+00:00"
---

# OpenUI

## 出来ること

- READMEによると、想像したUIを記述してライブ表示し、変更を依頼できます。HTMLをReact、Svelte、Web Componentsなどに変換できます。

## 目的・背景

- READMEでは、UIコンポーネント作成を楽しく、速く、柔軟にすることを目指し、W&BがLLMを使ったアプリケーション構築ツールの試作・検証にも利用していると説明しています。

## 依存関係

- READMEに記載された利用先はOpenAI、Groq、LiteLLM対応モデル、Ollamaです。利用するモデルや接続先に応じてAPIキー等の環境変数を設定します。ソースから実行する手順ではgitとuvを前提とし、Dockerでの実行方法も記載されています。

## 実行条件

- READMEのソース実行手順では、リポジトリを取得し、backendで `uv sync --frozen --extra litellm` を実行して環境を準備し、利用するLLMのAPIキーを設定して `python -m openui` を起動します。Ollama利用時はOllamaのインストールとモデル取得が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker手順では、利用するAPIキーと必要に応じて `OLLAMA_HOST` を環境変数として渡し、`ghcr.io/wandb/openui` コンテナをポート7878で起動します。別の手順として、backendでuv環境を同期し、APIキーを設定して `python -m openui` を実行できます。

## 変更履歴

- 2026-12-04: 初回登録
