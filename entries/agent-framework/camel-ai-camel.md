---
name: "CAMEL"
genre: "agent-framework"
url: "https://github.com/camel-ai/camel"
repo: "camel-ai/camel"
license: "Apache-2.0"
stars: 18152
language: "Python"
created: "2023-03-17"
updated: "2026-12-21"
forks: 2186
open_issues: 739
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 17
size_kb: 508996
archived: false
flags: ["unverified"]
risk_notes: "READMEは最大100万エージェントのシミュレーションなどの機能・規模を説明しているが、実用時の性能や再現性は独立確認していない。これらはプロジェクト側の説明として扱う。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:45:09.409256+00:00"
---

# CAMEL

## 出来ること

- CAMELのREADMEは、エージェント、タスク、プロンプト、モデル、シミュレーション環境を扱うマルチエージェント研究用フレームワークと説明している。データ生成、タスク自動化、世界シミュレーションの例を挙げ、状態を持つエージェントや複数エージェントの協調などを機能として紹介している。これらの規模・効果の説明はプロジェクト側の記述であり、独立実測ではない。

## 目的・背景

- プロジェクトは、エージェントを大規模に研究して行動、能力、潜在的リスクを調べることを目的に掲げている。

## 依存関係

- READMEのクイックスタートではPython環境とpipを使う。検索ツールの例は `camel-ai[web_tools]` を追加インストールし、OpenAI APIキーを環境変数または `.env` に設定する。READMEにあるこの例の依存条件を記載している。

## 実行条件

- READMEに記載されたクイックスタートは `pip install camel-ai`。ChatAgentでDuckDuckGo検索を行う例では `pip install 'camel-ai[web_tools]'` とOpenAI APIキーの設定後、README掲載のPythonコードを実行する。実機での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install camel-ai` でインストールする。2. READMEの検索例を使う場合は `pip install 'camel-ai[web_tools]'` を実行し、`OPENAI_API_KEY` を設定する（または `.env.example` を `.env` にコピーしてキーを記入する）。3. README掲載の `ModelFactory`、`ChatAgent`、`SearchToolkit` を使うPython例を実行する。

## 変更履歴

- 2026-12-22: 初回登録
