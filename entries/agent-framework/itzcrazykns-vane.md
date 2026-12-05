---
name: "Vane"
genre: "agent-framework"
url: "https://github.com/ItzCrazyKns/Vane"
repo: "ItzCrazyKns/Vane"
license: "MIT"
stars: 38321
language: "TypeScript"
created: "2024-04-09"
updated: "2026-09-01"
forks: 4319
open_issues: 393
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 113092
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/DivyanshT91162/status/2125833973205270704"]
fetched_at: "2026-11-26T09:21:07.303193+00:00"
---

# Vane

> 出典の確認日時: 2026-11-26 09:20 UTC ～ 2026-11-26 09:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEの説明では、SearxNGを使ったウェブ検索、ローカルのOllamaやOpenAI・Anthropic Claude・Google Gemini・Groq等のAIプロバイダーによる回答、出典付きの回答、ウェブ・議論・学術論文の検索、画像・動画検索、PDF・テキスト・画像のアップロード質問、ドメイン指定検索、天気・計算・株価等のウィジェットを提供する。これらはREADME記載の機能説明であり、独立した動作検証ではない。

## 目的・背景

- READMEは、検索をローカルハードウェアで実行し、ローカルLLMまたはクラウドプロバイダーと組み合わせて回答する、プライバシー重視のAI回答エンジンとしてVaneを紹介している。プライバシーや回答精度の実効性は独立検証していない。

## 依存関係

- Docker版はVaneとSearxNGを含むとREADMEに記載されている。既存SearxNGを使うslim版では、SearxNGのJSON形式とWolfram Alpha検索エンジンを有効にする必要がある。非Docker導入ではSearxNGが必要。AIプロバイダーやモデルはセットアップ画面で設定する。

## 実行条件

- README記載のDocker起動例は `docker run -d -p 3000:3000 -v vane-data:/home/vane/data --name vane itzcrazykns1337/vane:latest`。既存SearxNGを利用する場合は `SEARXNG_API_URL` を指定してslimイメージを起動する。非DockerではSearxNGのJSON形式とWolfram Alphaを有効化し、`npm i`、`npm run build`、`npm run start` の順で実行する。READMEにはOllama接続時のURL設定や、Linuxで `OLLAMA_HOST=0.0.0.0:11434` を設定してサービス再起動する対処も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨手順はDocker起動。`docker run -d -p 3000:3000 -v vane-data:/home/vane/data --name vane itzcrazykns1337/vane:latest` を実行し、起動後にブラウザーからアプリへアクセスしてセットアップ画面でAPIキーやモデル等を設定する。アクセス先URLは取得済みREADMEで非公開化されているため、ここでは特定できない。

## 変更履歴

- 2026-12-05: 初回登録
