---
name: "plotly.py"
genre: "other"
url: "https://github.com/plotly/plotly.py"
repo: "plotly/plotly.py"
license: "MIT"
stars: 19005
language: "Python"
created: "2013-11-21"
updated: "2026-12-25"
forks: 2958
open_issues: 742
commits_30d: 43
commit_cadence: "daily"
commits_90d: 100
size_kb: 440933
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Maxdkhye/status/2133127305476395244"]
fetched_at: "2026-12-26T04:05:14.516662+00:00"
---

# plotly.py

## 出来ること

- Pythonでインタラクティブなブラウザベースのグラフを作成できる。棒グラフなどの基本的な図に加え、科学向けグラフ、3Dグラフ、統計グラフ、SVGマップ、金融チャートなどに対応するとREADMEに記載されている。グラフはJupyterなどのノートブック、スタンドアロンHTML、Dashアプリで表示できる。

## 目的・背景

- 宣言的な高水準グラフ作成ライブラリとして、plotly.jsを基盤にしている。ゲーム経済や数値モデルでの利用は、データを可視化する用途として考えられる。

## 依存関係

- Plotly Expressを使う場合は、対応するDataFrameライブラリのインストールが必要。Jupyterウィジェットとして使う場合はjupyterとanywidgetが必要。静的画像出力にはKaleido 1.0以上とChromeまたはChromiumが必要。

## 実行条件

- Python環境でpipまたはcondaからインストールする。静的画像出力を使う場合はChromeまたはChromiumも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install plotly` の後、`import plotly.graph_objects as go`、`fig = go.Figure()`、`fig.add_trace(go.Bar(x=["a", "b", "c"], y=[1, 3, 2]))`、`fig.show()` の順に実行する。Plotly Expressを使う場合は `pip install plotly[express]` とし、対応DataFrameライブラリも用意する。

## 変更履歴

- 2026-12-26: 初回登録
