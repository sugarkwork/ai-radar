---
name: "OASIS"
genre: "agent-framework"
url: "https://github.com/camel-ai/oasis"
repo: "camel-ai/oasis"
stars: 5554
forks: 682
open_issues: 61
size_kb: 213035
language: "Python"
created: "2024-11-13"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 20
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2135222759169098027"]
fetched_at: "2026-12-22T13:30:25.375215+00:00"
---

# OASIS

## 出来ること

- READMEによると、LLMエージェントを使ってTwitter・Redditに似た環境をシミュレートできる。投稿、コメント、フォローなど23種類の操作と、興味・ホットスコアに基づく推薦を提供する。最大100万エージェントへの拡張を作者が説明している。

## 目的・背景

- 情報拡散、集団分極化、群集行動などの社会現象を、エージェント間の相互作用を通じて研究するための環境。

## 依存関係

- READMEの例ではcamel-oasisをインストールし、camel.modelsとcamel.typesを使用する。OpenAI APIキーとエージェントのプロフィールJSONを用意する。

## 実行条件

- Pythonの非同期コードを使用する。READMEはLinux、macOS、WindowsのBashまたはコマンドプロンプトでのAPIキー設定例を示す。掲載例のモデルはGPT-4o mini。エージェント数、活性化確率、ステップ数に応じてトークン消費が変わると作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install camel-oasis` を実行する。
2. `OPENAI_API_KEY` を環境変数に設定する。
3. READMEが案内する `user_data_36.json` を `./data/reddit` に配置する。
4. READMEのPython例に従い、ModelFactoryでモデルを作成し、generate_reddit_agent_graphでグラフを生成する。
5. oasis.makeでREDDIT環境を作り、reset後に手動操作とLLMActionをstepで実行し、closeで終了する。例は既存の指定DBを削除するため、保存したいDBがある場合はパスを変更する。

## 変更履歴

- 2026-12-22: 初回登録
