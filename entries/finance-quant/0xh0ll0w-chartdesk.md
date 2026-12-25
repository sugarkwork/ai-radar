---
name: "ChartDesk"
genre: "finance-quant"
url: "https://github.com/0xh0ll0w/ChartDesk"
repo: "0xh0ll0w/ChartDesk"
license: "AGPL-3.0"
stars: 34
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-13"
forks: 7
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 18333
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、この版のネイティブWindows/Linux動作とデスクトップインストールは未検証です。市場データの一部に遅延があるという投稿者の説明は、添付READMEからは確認できません。金融データの正確性や分析結果の有効性も独立検証されていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/_zheergen/status/2136339077225971953"]
fetched_at: "2026-12-25T11:33:30.063703+00:00"
---

# ChartDesk

## 出来ること

- チャート（11種類、テクニカル指標29種、描画ツール18種、同期チャート最大4面）、最大200件のアラート、ポートフォリオ管理、オプション情報、ファンダメンタルズ、マクロ指標、ニュース、カレンダー、リスク分析、売買記録を一つのアプリで扱うとREADMEに記載されています。アラートのTelegram通知は任意設定です。ブローカー接続や注文機能はなく、READMEは金融助言ではないと明記しています。

## 目的・背景

- READMEは、複数の金融調査ツールに分散する機能を一つのローカルアプリにまとめ、サブスクリプションやサーバー上のユーザーデータ保存を避ける目的を説明しています。TradingViewとは独立したプロジェクトで、同社のオープンソースLightweight Chartsをチャート描画に使用すると記載されています。

## 依存関係

- Python 3.9以降とモダンブラウザーが必要です。READMEによるとサーバーはPython標準ライブラリのみを使用し、pip/npmのインストール、ビルド工程、Docker、データベースは不要です。Telegram通知とFREDデータ用キーは任意です。

## 実行条件

- README記載の手順では、リリースZIPを取得して展開し、OS別スターターを起動します。WindowsはVBSスターター、macOSはターミナルから.commandファイル、Linuxは`sh start.sh`を使用します。ソースからはリポジトリを取得して`python start-server.py`を実行します。READMEは2.1版についてmacOSでChrome/WebKitの自動チェックを実施し、ネイティブWindows/Linuxとデスクトップインストールは未検証としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、[latest release](https://github.com/0xh0ll0w/ChartDesk/releases/latest)からZIPを取得して展開し、Python 3.9以降とブラウザーを用意してOS別スターターを起動します。ソース利用時はリポジトリを取得し、`python start-server.py`（macOS/Linuxは`python3`）を実行して、表示されたアドレスをブラウザーで開きます。

## 変更履歴

- 2026-12-25: 初回登録
