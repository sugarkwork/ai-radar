---
name: "Memary"
genre: "agent-framework"
url: "https://github.com/kingjulio8238/Memary"
repo: "kingjulio8238/Memary"
license: "MIT"
stars: 2670
language: "Jupyter Notebook"
created: "2024-04-10"
updated: "2024-10-22"
forks: 207
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12304
archived: false
flags: ["unverified"]
risk_notes: "READMEではPython 3.11.9以下を指定。OpenAIなどの外部APIキーとFalkorDBまたはNeo4jの設定例があり、ローカルモデル利用時はOllamaを案内している。README記載の機能・効果は独立実測されていない。更新日は2024-10-22で、測定データでは直近30日・90日のコミットはいずれも0。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136461460490391845"]
fetched_at: "2026-12-25T23:23:14.396896+00:00"
---

# Memary

## 出来ること

- READMEによると、ChatAgentに検索・vision・locate・stocksなどの既定ツールを含められ、独自ツールの追加・削除もできる。FalkorDB利用時はuser_idを指定した複数エージェントの例がある。知識グラフ検索や会話に応じたメモリ更新などの説明はREADME上の機能説明であり、独立した実測結果ではない。

## 目的・背景

- エージェントに会話をまたぐメモリと知識グラフを持たせ、既存エージェントへの組み込みや、簡単なReActエージェントの利用を目指すプロジェクトとして説明されている。

## 依存関係

- READMEの例では、モデル実行にOllama経由のローカルモデルまたはOpenAIモデル、データベースにFalkorDBまたはNeo4jを利用する。検索・位置情報などの既定ツール向けにPerplexity、Google Maps、Alpha Vantageの資格情報設定例もある。requirements.txtによる依存導入も案内されるが、個別パッケージの依存一覧は提示されたREADME本文から確認できない。

## 実行条件

- READMEはPython 3.11.9以下を指定。pipでmemaryをインストールする方法と、仮想環境でrequirements.txtを導入する方法を案内している。ローカルモデル利用時はOllamaを事前に用意し、必要な資格情報を.envに設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.11.9以下の環境で `pip install memary` を実行する。2. ローカルモデルを使う場合はOllamaを用意する。3. READMEの例に従って必要なAPIキーとFalkorDBまたはNeo4jの接続情報を `.env` に設定する。4. ユーザーペルソナを設定し、`cd streamlit_app` の後に `streamlit run app.py` を実行する。

## 変更履歴

- 2026-12-25: 初回登録
