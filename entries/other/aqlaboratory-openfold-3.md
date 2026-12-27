---
name: "OpenFold3-preview"
genre: "other"
url: "https://github.com/aqlaboratory/openfold-3"
repo: "aqlaboratory/openfold-3"
license: "Apache-2.0"
stars: 951
language: "Python"
created: "2025-10-21"
updated: "2026-12-23"
forks: 198
open_issues: 80
commits_30d: 50
commit_cadence: "daily"
commits_90d: 100
size_kb: 122398
archived: false
flags: ["unverified"]
risk_notes: "READMEはOpenFold3-previewを研究プレビューと位置付け、最終版は開発中としている。OpenBind-0はOpenFold3 >=0.5.0の既定パラメータで、preview2の重みは旧版が必要。README中のベンチマーク性能はプロジェクト側の報告であり、独立検証として扱っていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/peter_xie3/status/2124871261297729849"]
fetched_at: "2026-12-27T14:25:46.851832+00:00"
---

# OpenFold3-preview

## 出来ること

- 標準・非標準のタンパク質、RNA、DNA鎖および小分子の構造予測に対応する。ColabFoldサーバーまたはJackHMMER / hhblitsを使うMSA生成、タンパク質単量体向け構造テンプレート、複数GPUに分散する予測、メモリ制約のあるGPU向け設定、学習データ処理とモデル学習の機能をREADMEで案内している。

## 目的・背景

- Columbia UniversityのAlQuraishi LabとOpenFold consortiumによる、AlphaFold3のbitwise reproductionを目指す研究プレビュー。READMEはコミュニティからのフィードバック収集とOpenFoldエコシステム上で開発を始めるための公開と説明している。最終版は開発中で、全モダリティの完全な対応などが今後の作業として挙げられている。

## 依存関係

- READMEはMSA生成にColabFoldサーバー、またはJackHMMER / hhblitsを使う手順を挙げている。cuEquivarianceおよびDeepSpeed4Scienceのカーネルによる高速化にも対応すると説明している。依存パッケージの完全な一覧は提示されたREADME本文では確認できない。

## 実行条件

- READMEのクイックスタートは `pip install openfold3`、`setup_openfold` によるセットアップとパラメータ取得、`run_openfold predict --query_json=examples/example_inference_inputs/query_ubiquitin.json` による予測を案内している。環境によって環境変数の設定が必要な場合がある。対応OSや最低GPU要件は提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install openfold3` を実行する。2. `setup_openfold` を実行してインストールを設定し、モデルパラメータを取得する。3. `run_openfold predict --query_json=examples/example_inference_inputs/query_ubiquitin.json` を実行する。環境によってはREADMEが案内する環境変数設定も必要。

## 変更履歴

- 2026-12-27: 初回登録
