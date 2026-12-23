---
name: "Qullamaggie Setups Scanner"
genre: "finance-quant"
url: "https://github.com/axidzz/Qullamaggie-Setups"
repo: "axidzz/Qullamaggie-Setups"
license: "MIT"
stars: 39
language: "Python"
created: "2026-08-06"
updated: "2026-08-07"
forks: 17
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 78
archived: false
flags: ["unverified"]
risk_notes: "READMEにあるAlpacaのデータ範囲、yfinanceの制限、TradingView無料アカウントでの利用可否などは開発者の説明です。本確認では外部資料や実機で独立検証していません。スコアやセットアップは作者独自の解釈・調整とREADMEに記載されており、投資成果やシグナルの有効性は確認されていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2135614042836468064"]
fetched_at: "2026-12-23T18:29:15.447908+00:00"
---

# Qullamaggie Setups Scanner

## 出来ること

- READMEによると、Pythonスキャナーが流動性で絞った約1,200銘柄を対象に、Breakout、Episodic Pivot、Parabolic Short、Parabolic Longの候補を各0～100点で評価し、CSVとHTMLダッシュボードを出力します。ダッシュボードにはポジションサイズ計算機と、最近発生したセットアップの一覧があります。TradingView用Pine Script指標はチャート上でスコアや視覚的なセットアップ情報を表示すると説明されています。

## 目的・背景

- READMEでは、公開されているKristjan “Qullamaggie” Kullamägi氏の売買手法の説明をもとにした、個人のスイングトレード研究用ツールとされています。手法やスコアは作者による解釈・調整で、本人との提携・承認はないと記載されています。READMEはスクリーナーを候補探し用とし、金融助言ではなく、売買実行や成果保証を行わないと説明しています。

## 依存関係

- READMEの手順ではPythonをインストールし、プロジェクト内のsetup_windows.batを実行して必要なPythonパッケージを導入します。データ取得にはAlpacaのAPIキーとシークレットを設定する手順があり、未設定時はyfinanceへ自動フォールバックするとREADMEに記載されています。

## 実行条件

- READMEの記載では、Windowsではqullamaggie_scanner.pyをダブルクリックするか、python qullamaggie_scanner.pyを実行します。refresh_universe.pyは流動性銘柄キャッシュの月次更新に使います。出力先はスクリプトと同じ場所のscan_results/です。Pine Script指標はTradingViewのPine Editorへ貼り付けてチャートに追加する手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubのCodeからZIPをダウンロードして展開します。
2. Pythonを用意し、フォルダー内のsetup_windows.batを実行します。
3. READMEの案内に沿ってAlpacaに登録し、キーとシークレットをalpaca_config.jsonに設定します。READMEではyfinanceへのフォールバックも説明されています。
4. qullamaggie_scanner.pyを起動し、scan_results/のCSVまたはHTMLを確認します。
5. Qullamaggie_Setups.pineの内容をTradingViewのPine Editorに貼り付け、Add to Chartを選びます。

## 変更履歴

- 2026-12-23: 初回登録
