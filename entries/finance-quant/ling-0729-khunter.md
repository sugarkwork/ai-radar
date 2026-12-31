---
name: "KHunter"
genre: "finance-quant"
url: "https://github.com/ling-0729/KHunter"
repo: "ling-0729/KHunter"
license: "unknown"
stars: 890
language: "Python"
created: "2026-03-26"
updated: "2026-12-22"
forks: 239
open_issues: 11
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 21
size_kb: 3104
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はOpenAlgo Desktop、TradingView自動売買、複数ブローカー接続、オプション分析、MCP連携を主張するが、対象リポジトリREADMEはKHunterというA株向け量化取引システムを説明している。元投稿の製品・機能をこのリポジトリに帰属させる根拠はない。 元投稿はOpenAlgo Desktopについて述べており、このリポジトリのREADMEはKHunterというA株向けPythonシステムを説明している。元投稿のTradingView連携、40社の接続、17種のオプション分析、MCP対応などはこのリポジトリの根拠として確認できない。READMEではライセンスも確認できないため、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/_zheergen/status/2138145177730727990"]
fetched_at: "2026-12-31T07:13:08.805310+00:00"
---

# KHunter

## 出来ること

- READMEによると、A株の選股、売買タイミング判定、リスク制御、バックテスト、Web管理画面を備える。複数の選股・择时策略、七態の市場状態判定、ポジション上限、利確・損切り・トレーリングストップなどを説明している。

## 目的・背景

- READMEは、個人投資家向けにデータから取引までの量化取引ワークフローをまとめるシステムと説明している。記載された機能や効果はリポジトリ作者の説明であり、独立した運用実績の確認ではない。

## 依存関係

- READMEはpipまたはcondaの利用を案内し、依存パッケージをrequirements.txtからインストールする手順を示している。個別の依存パッケージ一覧はここでは記載しない。

## 実行条件

- README記載の環境要件はPython 3.10以上。案内されている起動例は `python main.py web` で、Web画面の既定ポートは5001。データ更新や機能の一部はデータソースに依存し、READMEは無料データ源の安定性に関する制約と、Tushare API token利用の案内を記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/ling-0729/KHunter.git`、`cd KHunter`、`pip install -r requirements.txt`、`python main.py web`。初回はWeb画面でデータを初期化し、データ更新を実行するよう案内されている。

## 変更履歴

- 2026-12-31: 初回登録
