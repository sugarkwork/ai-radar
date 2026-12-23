---
name: "PyMC"
genre: "finance-quant"
url: "https://github.com/pymc-devs/pymc"
repo: "pymc-devs/pymc"
license: "unknown"
stars: 9895
language: "Python"
created: "2009-05-05"
updated: "2026-12-22"
forks: 2457
open_issues: 491
commits_30d: 27
commit_cadence: "daily"
commits_90d: 100
size_kb: 546031
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認した例は植物成長の合成データを使うベイズ推論であり、市場予測、予測区間の較正、市場変化の検出、バックテストの頑健性は確認していない。投稿者が挙げる金融用途の実用性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:24:16.023636+00:00"
---

# PyMC

## 出来ること

- ベイズ統計モデリング用のPythonパッケージ。READMEは高度なMCMCと変分推論を挙げ、モデル定義、事前予測、観測データに条件づけたパラメータ推論、事後予測、介入によるシナリオ予測の例を示している。投稿者はPyMCを、単一の予測値ではなく確率を伴う結果範囲を扱う道具として紹介しているが、READMEの例は市場データや市場予測区間を扱っていない。

## 目的・背景

- READMEによると、PyMCは柔軟で拡張可能なベイズ統計モデリングを目的とし、MCMCおよび変分推論アルゴリズムに重点を置く。市場用途への言及は投稿者による提案。

## 依存関係

- READMEはPyTensorへの依存を明記し、計算最適化、動的なCまたはJAXコンパイル、NumPyのブロードキャストと高度なインデックス操作などを説明している。追加の依存条件は添付READMEから確認できない。

## 実行条件

- READMEはシステムへのインストール方法を公式インストールガイドに案内している。OSやバージョンなど具体的な実行条件は添付READMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例の流れは、`import pymc as pm`で読み込み、`pm.Model`内でデータ・パラメータ・尤度を定義し、`pm.sample_prior_predictive`で事前予測データを生成、`pm.observe`で観測値に条件づけて`pm.sample`を実行する。その後、`pm.set_data`と`pm.sample_posterior_predictive`で新しい入力の予測を行う。掲載例は植物成長の合成データを使った説明であり、金融データ向け手順ではない。

## 変更履歴

- 2026-12-23: 初回登録
