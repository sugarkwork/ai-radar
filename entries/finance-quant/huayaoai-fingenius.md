---
name: "FinGenius"
genre: "finance-quant"
url: "https://github.com/HuaYaoAI/FinGenius"
repo: "HuaYaoAI/FinGenius"
license: "GPL-3.0"
stars: 2759
language: "Python"
created: "2025-05-20"
updated: "2025-08-06"
forks: 763
open_issues: 44
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3046
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文はChartDeskというTradingView系チャート端末の機能を主張していますが、対象リポジトリのREADMEはFinGeniusというA株向けAI金融分析プラットフォームを説明しています。投稿にあるチャート端末の機能はこのREADMEから確認できません。 投稿本文はChartDeskというTradingView系チャート端末を説明していますが、対象リポジトリのREADMEはFinGeniusというA株向けAI金融分析プラットフォームを説明しています。投稿にあるチャート機能、対応市場、価格アラート、オプション分析、財務情報、マクロデータ、ポートフォリオ機能は、このREADMEでは確認できません。README記載のAI分析出力は投資助言ではなく、README自身が学習・研究用途としています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/_zheergen/status/2136339077225971953"]
fetched_at: "2026-12-25T11:33:44.611993+00:00"
---

# FinGenius

## 出来ること

- READMEによると、FinGeniusはA株向けのAI金融分析プラットフォームです。Research環境で複数の分析エージェントが調査し、Battle環境で複数ラウンドの議論と投票を行い、HTMLレポートを生成すると説明されています。READMEは、舆情・游资・風控・技術・チップ・大口注文の異動を扱う6エージェントを公開中としています。

## 目的・背景

- READMEは、A株市場に特化した金融分析を目的として説明し、出力はAIによる推演で投資助言ではないと明記しています。機能や分析品質に関する説明はリポジトリ作者の記述であり、独立した実測結果は提示されていません。

## 依存関係

- READMEにはPython 3.12環境の作成方法と、`requirements.txt`から依存関係をインストールする手順があります。LLM APIの設定が必要で、例としてモデル名、APIのbase URL、APIキー、トークン数、temperatureを含むTOML設定が示されています。具体的な依存パッケージ一覧やAPIの料金・利用条件は、提示されたREADME本文では確認できません。

## 実行条件

- README記載の実行例は `python main.py 股票代码` です。READMEはPython 3.12以上のバッジを掲示し、condaまたはuvによる環境構築を案内しています。LLM APIキーを設定して実行する想定です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのuv手順では、リポジトリをcloneし、`uv venv --python 3.12`で環境を作成して有効化した後、`uv pip install -r requirements.txt`を実行します。`config/config.example.toml`を`config/config.toml`へコピーしてLLM API設定を記入し、`python main.py 000001`のように株式コードを指定して起動します。

## 変更履歴

- 2026-12-25: 初回登録
