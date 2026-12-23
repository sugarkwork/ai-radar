---
name: "QSTrader"
genre: "finance-quant"
url: "https://github.com/mhallsmoore/qstrader"
repo: "mhallsmoore/qstrader"
license: "MIT"
stars: 3501
language: "Python"
created: "2015-12-04"
updated: "2024-06-30"
forks: 928
open_issues: 16
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 843
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEは「active development」と述べる一方、取得済みリポジトリ指標では最終更新が2024-06-30、直近30日・90日のコミットがともに0件。 READMEは「active development」と述べていますが、取得済み指標では最終更新が2024-06-30で、直近30日・90日のコミットはいずれも0件です。バックテストの実運用上の有効性や再現性は独立確認していません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:26:52.416439+00:00"
---

# QSTrader

## 出来ること

- 公式READMEによると、QSTraderはロング・ショート株式およびETF向けの、スケジュール駆動型バックテストフレームワークです。シグナル生成、ポートフォリオ構築、リスク管理、約定、証券会社の会計処理をモジュール化し、バックテストの成績統計やJSON形式の統計出力も提供すると説明されています。

## 目的・背景

- READMEは、現実的な取引処理を含むエンドツーエンドのバックテストを行い、利用者が各モジュールを拡張・継承・置換できる構成を意図していると説明しています。戦略の利益や将来の成績を保証するものではありません。

## 依存関係

- README記載の導入方法はPython環境とpipを使います。conda環境を作る方法、またはvenvで仮想環境を作る方法が示されています。

## 実行条件

- READMEはPython 3.9、3.10、3.11、3.12をサポートすると記載しています。60/40サンプルではYahoo FinanceのSPYとAGGの日足OHLCデータをCSVで用意する手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、仮想環境を有効化して `pip3 install qstrader` を実行します。`examples/sixty_forty.py` を取得し、SPYとAGGの履歴データをCSVとして同じディレクトリに保存した後、`python sixty_forty.py` を実行します。READMEは実行後に月次リバランスを含むバックテストが走り、完了後に成績レポートが表示されると説明しています。

## 変更履歴

- 2026-12-23: 初回登録
