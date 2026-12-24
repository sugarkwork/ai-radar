---
name: "build-ai-agents-free"
genre: "agent-framework"
url: "https://github.com/Moh4696/build-ai-agents-free"
repo: "Moh4696/build-ai-agents-free"
license: "MIT"
stars: 406
language: "Python"
created: "2026-07-08"
updated: "2026-07-08"
forks: 117
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 15
archived: false
flags: ["unverified"]
risk_notes: "GroqやGeminiの無料枠、カード要否、モデルの提供状況は変わる可能性がある。README記載の料金・利用条件は公式の料金表やAPI文書で独立確認していないため、現行条件は不明。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2136056039044739427"]
fetched_at: "2026-12-24T14:32:06.773066+00:00"
---

# build-ai-agents-free

## 出来ること

- LangChainの`create_agent`を使ったエージェントの作成、DuckDuckGo検索ツールと自作関数の追加、会話の記憶などを段階的に扱う。READMEには、モデルがツールを選んで呼び出し、結果を見て次の処理を決める流れの説明とコード例がある。READMEの説明に基づく内容で、実際の動作は独立検証していない。

## 目的・背景

- 初心者が有料APIの初期費用をかけずにAIエージェントを学ぶことを目的としている。READMEはGroqまたはGeminiの無料枠を利用する構成を掲げるが、無料条件やモデルの提供状況は変わり得るとしている。

## 依存関係

- READMEの手順ではPython、`langchain[groq]`、`python-dotenv`を導入し、ツール追加時に`duckduckgo-search`と`langchain-community`もインストールする。Groq APIキーを`.env`に設定する例がある。

## 実行条件

- READMEではPython 3.10以上を案内し、ターミナルからPythonコードを実行する手順を掲載。Groqモデルを使う例ではGroq APIキーが必要。無料枠やカード要否などの現行条件は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に沿ってPython 3.10以上を用意し、`pip install -U "langchain[groq]" python-dotenv`を実行。Groq APIキーを`.env`に設定し、README掲載の`create_agent`と`ChatGroq`を使うコードを実行する。検索・自作ツールの例では`python3 -m pip install -U duckduckgo-search langchain-community`を追加する。

## 変更履歴

- 2026-12-24: 初回登録
