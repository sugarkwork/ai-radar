---
name: "ZVT"
genre: "finance-quant"
url: "https://github.com/zvtvz/zvt"
repo: "zvtvz/zvt"
license: "MIT"
stars: 4353
language: "Python"
created: "2019-04-04"
updated: "2026-07-01"
forks: 1012
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 44870
archived: false
flags: ["unverified"]
risk_notes: "READMEは後方互換性を保証せず、アップグレードに注意するよう記載しています。予測例の成績や実取引での有効性はREADMEから確認できません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:46:25.899233+00:00"
---

# ZVT

## 出来ること

- READMEでは、中国株・米国株・香港株のデータ取得例、データの照会、機械学習モデルの学習・予測・結果表示を紹介しています。Dash・Plotly UIはバックテストと研究向けで、リアルタイム市場データとユーザー操作には適さないと記載されています。REST APIと独立UIの構成は、リアルタイム市場データやユーザー操作に向くと説明されています。これらはREADMEの説明であり、予測成績や実取引の有効性を示すものではありません。

## 目的・背景

- READMEは、ZVTを株式取引のためのデータ・分析・表示システムとして説明し、データ、factor、traderなどの概念を挙げています。著者は、システムの追加要素が利用者に有用かどうかは各自で評価するよう記載しています。

## 依存関係

- READMEのREST API手順では、uvicornのインストールを案内しています。完全な依存関係一覧は添付README内では確認できません。

## 実行条件

- READMEはPython 3向けのpipインストール例を示しています。Dash・Plotly UIの例はデータ、factor、traderに依存すると記載されています。REST API構成ではuvicornをインストールし、zvt_serverを起動する手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従う場合、`python3 -m pip install -U zvt`でインストールします。Pythonで`Stock.record_data(provider="em")`を呼び出して株式データを取得し、`Stock1dHfqKdata.record_data(...)`で指定銘柄の日足データを取得します。続けて`MaStockMLMachine(...)`を作成し、`train()`、`predict()`、`draw_result(...)`を呼び出す例が掲載されています。これはREADMEに記載された例で、実行結果や予測性能を独立に確認したものではありません。

## 変更履歴

- 2026-12-23: 初回登録
