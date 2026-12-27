---
name: "CSP (Point72)"
genre: "finance-quant"
url: "https://github.com/Point72/csp"
repo: "Point72/csp"
license: "Apache-2.0"
stars: 524
language: "Python"
created: "2024-01-22"
updated: "2026-12-27"
forks: 108
open_issues: 76
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 33
size_kb: 5873
archived: false
flags: ["unverified"]
risk_notes: "取引成績や投資上の有効性はREADMEで示されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137029951027290573"]
fetched_at: "2026-12-27T10:53:43.421064+00:00"
---

# CSP (Point72)

## 出来ること

- C++の複合イベントグラフ処理エンジンとPythonバインディングを持つ、高性能なリアクティブ・ストリーム処理ライブラリ。シミュレーションとリアルタイム処理のタイムステップを切り替えられ、静的・ストリーミングデータの入力／出力アダプターや、計算用C++ノードを拡張できる。READMEの例ではPythonでbidとaskからspreadを計算する。

## 目的・背景

- イベント駆動コードをシミュレーションで試し、コードを変更せずリアルタイム処理へ展開することを高水準の目標としている。READMEはPoint72のHigh Frequency Algoチームで開発され、社内利用者も貢献したと記載。

## 依存関係

- READMEの記載では、処理エンジンはC++で、Pythonバインディングを通じて利用する。詳細な依存パッケージはREADMEに記載されていない。

## 実行条件

- READMEのバッジにPython 3.10、3.11、3.12、3.13、3.14の対応表示がある。実行例はPythonからcspを読み込み、csp.runでグラフを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例にならい、Pythonでcspとcsp.tsを読み込み、@csp.node関数で有効なbid/askの差を返すノードを定義する。@csp.graph内で入力とノードを接続し、csp.run(my_graph, starttime=datetime.utcnow())を実行する。READMEの例は定数入力を使い、csp.printでbid、ask、spreadを出力する。

## 変更履歴

- 2026-12-27: 初回登録
