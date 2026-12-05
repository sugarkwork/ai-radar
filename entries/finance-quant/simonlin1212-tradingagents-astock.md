---
name: "TradingAgents-Astock"
genre: "finance-quant"
url: "https://github.com/simonlin1212/TradingAgents-astock"
repo: "simonlin1212/TradingAgents-astock"
license: "Apache-2.0"
stars: 4165
language: "Python"
created: "2026-05-13"
updated: "2026-10-30"
forks: 1031
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 36
size_kb: 4183
archived: false
flags: ["unverified"]
risk_notes: "READMEが述べるデータ取得範囲や機能、投資分析上の有用性、データソースの無料利用可否・継続性は独立確認していない。バックテストの期間、手数料、検証条件および実績も確認できず、将来の収益を示す根拠ではない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Edmils66/status/2129145755109589418"]
fetched_at: "2026-12-05T12:19:58.888026+00:00"
---

# TradingAgents-Astock

## 出来ること

- READMEによると、A株向けに7種類の分析エージェントを備え、強気・弱気の投研議論、リスク議論、Research ManagerとPortfolio Managerによる分析を行う構成。行情、ニュース、財務、政策、資金動向などを扱うと説明されている。これはREADMEの機能説明であり、独立した実用性や予測精度の確認ではない。

## 目的・背景

- READMEは、米国株向けの上流TradingAgentsをA株向けに特化し、A株のデータ、分析役割、取引ルールを扱う研究・教育向けの実装と説明している。投資助言や投資サービスを提供するものではないとも記載。

## 依存関係

- README記載の環境準備はPython 3.10以上、リポジトリの取得、`pip install -e .`。Dockerは任意で、ローカル利用には不要との説明。Gemini利用時には追加パッケージのインストール例があり、Claude Agent SDKを利用する場合は`[agentsdk]` extraが示されている。

## 実行条件

- LLM利用にはプロバイダーに応じたAPIキーと設定が必要とREADMEに記載されている。標準構成では1回の分析に30〜50回のLLM呼び出しが必要との説明。API費用や各プロバイダーの利用条件はここでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Python 3.10以上の環境でリポジトリを取得し、`pip install -e .`を実行する。選択したLLMプロバイダーのAPIキーをプロジェクトルートの`.env`に設定し、`TradingAgentsGraph`へ`llm_provider`、`deep_think_llm`、`quick_think_llm`、`output_language`を指定するPythonコードを用意して実行する。READMEには`uv run python main.py`および`streamlit run web/app.py`の起動例もある。

## 変更履歴

- 2026-12-05: 初回登録
