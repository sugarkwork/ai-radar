---
name: "StatsForecast"
genre: "finance-quant"
url: "https://github.com/Nixtla/statsforecast"
flags: ["unverified"]
risk_notes: "READMEが説明するのは一般的な時系列予測機能です。金融市場での予測性能、取引への有効性、利益は確認されていません。"
repo: "Nixtla/statsforecast"
stars: 5039
forks: 471
open_issues: 216
size_kb: 296520
language: "Python"
created: "2021-11-24"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 49
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:25:47.233054+00:00"
---

# StatsForecast

## 出来ること

- 単変量時系列向けに、AutoARIMA、AutoETS、AutoCES、Thetaなどの統計・計量経済モデルを提供するPythonライブラリ。確率的予測と予測区間、外生変数、異常検知に対応するとREADMEに記載されています。READMEは高性能も主張していますが、ここでは独立実測として扱いません。

## 目的・背景

- READMEによると、本番環境での予測やベンチマークに使えるライブラリとして作られ、多数の時系列を効率よく扱うことを目指しています。金融市場での予測性能や取引成果を示す根拠はREADMEにありません。

## 依存関係

- READMEの最小例はPythonからstatsforecastを読み込み、付属のAirPassengersDFとAutoARIMAを使います。具体的な依存パッケージ一覧はここに提示されたREADME本文では確認できません。

## 実行条件

- READMEに記載された導入方法は pip install statsforecast または conda install -c conda-forge statsforecast です。最小例では freq='ME'、season_length=12 を設定し、fit後にh=12、level=[95]で予測しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、statsforecastからStatsForecast、statsforecast.modelsからAutoARIMA、statsforecast.utilsからAirPassengersDFを読み込みます。AutoARIMA(season_length=12)をモデルに指定してStatsForecastを初期化し、データをfitした後、predict(h=12, level=[95])を呼び出します。

## 変更履歴

- 2026-12-23: 初回登録
