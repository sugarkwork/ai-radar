---
name: "MLForecast"
genre: "finance-quant"
url: "https://github.com/Nixtla/mlforecast"
repo: "Nixtla/mlforecast"
license: "Apache-2.0"
stars: 1322
language: "Python"
created: "2021-04-26"
updated: "2026-12-18"
forks: 169
open_issues: 54
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 69
size_kb: 42131
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:43:47.677284+00:00"
---

# MLForecast

## 出来ること

- 公式READMEでは、機械学習モデルを使った時系列予測、ラグ・ラグ変換・日付特徴量の利用、外生変数と静的共変量、Conformal Predictionによる予測区間を機能として挙げています。pandas、polars、spark、dask、rayとの互換性も説明されています。これらはREADMEの説明であり、独立した実測結果ではありません。

## 目的・背景

- READMEは、本番環境で使える時系列予測ライブラリとして作成したと説明しています。複数の時系列を対象にモデルを学習・評価・選択する案内もあります。金融市場や投資成果に特化した説明はREADMEにありません。

## 依存関係

- READMEの利用例はpandas形式のデータ、scikit-learn APIに従う回帰モデル、LightGBM、scikit-learnを使います。READMEにはPyPIまたはconda-forgeからのインストール方法があります。

## 実行条件

- READMEにはPythonの利用例と、PyPIおよびconda-forgeでの配布が示されています。対応Pythonバージョンや詳細な環境条件は、添付READMEの記載範囲では特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install mlforecast`で導入し、各時系列の識別子・日時・値を含むlong形式のデータを用意します。予測モデルと`MLForecast`を設定して`fit(series, static_features=['static_0'])`で学習し、`predict(14)`で次の14期間を予測します。これはREADME掲載手順で、実行確認済みという意味ではありません。

## 変更履歴

- 2026-12-22: 初回登録
