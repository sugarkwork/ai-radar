---
name: "J.P. Morgan Python Training"
genre: "finance-quant"
url: "https://github.com/jpmorganchase/python-training"
repo: "jpmorganchase/python-training"
stars: 14636
forks: 2323
open_issues: 7
size_kb: 1656
language: "Jupyter Notebook"
created: "2019-07-25"
updated: "2026-11-13"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135956633935380598"]
fetched_at: "2026-12-25T02:31:31.431692+00:00"
---

# J.P. Morgan Python Training

## 出来ること

- Pythonの数値計算とデータ可視化を学ぶ教材。金融データの提供元はAlpha Vantage。空港・航路データにはOpenFlights.orgを利用する。売買実行、予測モデル、バックテストの機能はREADMEでは確認できない。

## 目的・背景

- J.P. Morganのビジネスアナリスト、トレーダー、一部の顧客向けに設計された入門コース。技術者やトレーダーが対面で進行する研修を想定し、正式なプログラミング教育を受けていない学習者にも複雑な話題を紹介する。

## 依存関係

- READMEはクラウド実行基盤としてBinderを挙げる。金融データの取得にはAlpha VantageのAPIキーを設定する。ローカル環境のパッケージ一覧やバージョンはREADMEに記載されていない。

## 実行条件

- READMEにBinderの起動リンクとAPIキー設定用の.env.exampleへの案内がある。対応OS、Pythonのバージョン、Alpha Vantageの料金・利用上限はREADMEからは確認できない。ソフトウェアのライセンスはApache 2.0。第三者のデータやサービスへの言及は教育目的とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLaunch Cloud InstanceリンクからBinder上のJupyterLabを開く。金融データを使う場合は.env.exampleを参照して自身のAlpha Vantage APIキーを設定する。READMEでは旧IEX Cloud利用ノートブックをAlpha Vantageへ移行したと説明している。

## 変更履歴

- 2026-12-25: 初回登録
