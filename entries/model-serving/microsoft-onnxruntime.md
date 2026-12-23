---
name: "ONNX Runtime"
genre: "model-serving"
url: "https://github.com/microsoft/onnxruntime"
repo: "microsoft/onnxruntime"
flags: ["unverified"]
risk_notes: "READMEには具体的な依存パッケージやOS別の実行要件の記載がない。元投稿の404発生報告は取得済みのリポジトリ情報と現時点で一致せず、当時の障害原因は不明。"
stars: 271
forks: 168
open_issues: 2041
size_kb: 1611240
language: "C++"
created: "2018-11-10"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/superdoccimo/status/2122854674193584329"]
fetched_at: "2026-12-23T10:20:12.286584+00:00"
---

# ONNX Runtime

## 出来ること

- 公式READMEによると、ONNX Runtimeはクロスプラットフォームの機械学習推論・学習アクセラレーター。PyTorch、TensorFlow/Keras、scikit-learn、LightGBM、XGBoostなどのモデルを推論に利用できる。

## 目的・背景

- ハードウェアアクセラレーターやグラフ最適化を活用して推論性能の改善を目指す。公式READMEは、既存のPyTorch学習スクリプトへの1行の追加による複数ノードのNVIDIA GPUでのTransformer学習高速化も説明している。性能向上幅はREADMEでは示されていない。

## 依存関係

- 利用するモデルやハードウェアに応じて構成が異なる。READMEはハードウェア、ドライバー、OSとの互換性に言及しているが、具体的な依存パッケージとバージョンは記載していない。

## 実行条件

- 推論は複数のハードウェアとOSを対象とする。READMEに記載された複数ノードでの学習高速化はNVIDIA GPUと既存のPyTorch学習スクリプトを前提としている。MITライセンス。プロジェクトは利用データを収集してMicrosoftに送信する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ドキュメント（https://onnxruntime.ai/docs）から推論または学習の説明を選び、READMEの案内するサンプルを参照する。推論例は https://github.com/microsoft/onnxruntime-inference-examples、学習例は https://github.com/microsoft/onnxruntime-training-examples。README自体にはインストール・実行コマンドの記載はない。

## 変更履歴

- 2026-12-23: 初回登録
