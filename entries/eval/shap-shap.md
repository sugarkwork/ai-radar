---
name: "SHAP"
genre: "eval"
url: "https://github.com/shap/shap"
repo: "shap/shap"
license: "MIT"
stars: 25950
language: "Jupyter Notebook"
created: "2016-11-22"
updated: "2026-12-25"
forks: 3854
open_issues: 1080
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 99
size_kb: 292819
archived: false
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136556083590443018"]
fetched_at: "2026-12-25T23:05:51.268809+00:00"
---

# SHAP

## 出来ること

- 機械学習モデルの出力を、ゲーム理論のShapley値とその拡張を使って説明する。公式READMEには、特徴量ごとの寄与を示すwaterfall、force、scatter、beeswarm、barなどの可視化例がある。

## 目的・背景

- モデル出力に対する特徴量の寄与を説明するためのライブラリ。READMEでは、木アンサンブル向けの高速な厳密アルゴリズムや、自然言語モデル・深層学習モデル向けの説明方法も紹介している。

## 依存関係

- READMEは最小対応依存関係の方針としてSPEC 0に従うと記載。例ではXGBoost、Transformers、TensorFlow/Kerasなどを用途に応じて使用する。

## 実行条件

- PyPIまたはconda-forgeからインストールできる。GPU版Tree SHAPは別パッケージshap-cudaをcuda extra付きで導入する方法が案内されている。具体的なOSやPythonの対応範囲は、このREADME本文では特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのXGBoost例では、`pip install shap`で導入し、`import shap`後に学習済みモデルを`shap.Explainer(model)`へ渡して説明値を計算し、`shap.plots.waterfall(shap_values[0])`で最初の予測を可視化する。例の実行にはXGBoost等、選んだモデルに対応する依存パッケージが必要。

## 変更履歴

- 2026-12-25: 初回登録
