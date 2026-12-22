---
name: "Supervision"
genre: "other"
url: "https://github.com/roboflow/supervision"
repo: "roboflow/supervision"
license: "MIT"
language: "Python"
created: "2022-11-28"
updated: "2026-12-21"
archived: false
stars: 52230
forks: 5039
open_issues: 66
size_kb: 5639147
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135015683885088938"]
fetched_at: "2026-12-22T00:40:12.039461+00:00"
---

# Supervision

## 出来ること

- 公式READMEによると、複数の対応フレームワークの予測結果を `sv.Detections` にそろえ、画像・動画の注釈、領域やラインのカウント、小物体の切り出し、データセット変換、モデル評価に利用できます。READMEには、検出結果を信頼度で絞り、ポリゴン領域への包含を判定して画像に描画する例もあります。

## 目的・背景

- 既存の検出モデルを使い続けながら、モデルごとの出力を共通形式に変換して周辺処理を組み立てるためのPythonツールキットとして紹介されています。これらは公式READMEの説明であり、個別環境での性能や効果を独立に確認したものではありません。

## 依存関係

- READMEではコアパッケージの依存として NumPy、SciPy、Pillow、Matplotlib、PyAV と小規模なユーティリティを挙げています。メトリクス結果の pandas 出力には `metrics` extra が必要と記載されています。

## 実行条件

- READMEでは Python 3.10 以上の環境に pip でインストールする手順を案内しています。例によっては RF-DETR や Ultralytics などの別パッケージ、または Roboflow Inference 用の API キーが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10 以上の環境で `pip install supervision` を実行します。READMEの例では、モデルの予測結果を `sv.Detections` として扱い、`sv.BoxAnnotator()` や `sv.LabelAnnotator()` で画像に注釈を描画します。

## 変更履歴

- 2026-12-22: 初回登録
