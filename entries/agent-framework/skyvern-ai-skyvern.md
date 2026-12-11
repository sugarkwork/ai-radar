---
name: "Skyvern"
genre: "agent-framework"
url: "https://github.com/Skyvern-AI/skyvern"
repo: "Skyvern-AI/skyvern"
license: "AGPL-3.0"
stars: 23660
language: "Python"
created: "2024-02-28"
updated: "2026-12-11"
forks: 2277
open_issues: 327
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 701945
archived: false
flags: ["unverified"]
risk_notes: "投稿は画面を視覚的に認識しDOM解析やXPathに依存しないと説明しているが、READMEではVision LLMによる操作と記載されており、「DOM parsingを使わない」とまでは確認できない。 pip導入ではPython 3.11〜3.13が必要。WindowsではRust、VS CodeのC++開発ツール、Windows SDKもREADMEに記載。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/RoundtableSpace/status/2121237898431283689"]
fetched_at: "2026-12-11T14:19:00.753581+00:00"
---

# Skyvern

## 出来ること

- 公式READMEによると、SkyvernはLLMとコンピュータビジョンでブラウザー上のワークフローを自動化する。Playwright互換SDKはPlaywrightにAI機能を追加し、自然言語での操作、データ抽出、ページ状態の検証、複数段階タスクの実行に対応する。ノーコードのワークフロービルダーも提供する。READMEは、Vision LLMを使ってウェブサイトを理解し操作すると説明している。

## 目的・背景

- READMEは、従来のサイト別スクリプトがDOM解析やXPathによる操作に依存し、レイアウト変更で壊れやすい点を背景として挙げる。Skyvernは視覚要素を操作に結びつけ、事前定義したXPathやセレクターだけに依存しない方式を採ると説明している。これらの利点はREADMEでの説明であり、独立した性能検証ではない。

## 依存関係

- pipでローカルAPIサーバーを導入する場合は `pip install "skyvern[server]"` を使用する。UIはpipパッケージに含まれず、Docker Composeまたはソース checkout が必要。Windowsでpip導入する場合、READMEはRust、VS CodeのC++開発ツール、Windows SDKを追加要件として挙げる。

## 実行条件

- README記載のpipローカル構成はPython 3.11、3.12、または3.13が必要。`skyvern quickstart` は既定でSQLiteを使用する。Docker Compose構成はPostgres、API、UIを含み、Docker Desktopが必要。Docker構成では `.env` にLLMプロバイダーのAPIキーを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python環境では `pip install "skyvern[server]"` の後に `skyvern quickstart` を実行する。既定のDBはSQLite。UIも含むDocker構成では、公式リポジトリをcloneし、`.env` にLLMプロバイダーのAPIキーを設定して `docker compose up -d` を実行する。これらはREADME記載の手順で、ここでは実行していない。

## 変更履歴

- 2026-12-11: 初回登録
