---
name: "OpenVINO"
genre: "model-serving"
url: "https://github.com/openvinotoolkit/openvino"
repo: "openvinotoolkit/openvino"
license: "Apache-2.0"
stars: 13943
language: "C++"
created: "2018-10-15"
updated: "2026-12-26"
forks: 3941
open_issues: 1700
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1077968
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124299338415309254"]
fetched_at: "2026-12-26T18:01:54.765888+00:00"
---

# OpenVINO

## 出来ること

- 深層学習モデルを最適化して推論に利用するツールキットです。READMEではCPU（x86、ARM）、Intel内蔵・独立GPU、Intel NPUでの推論に対応すると説明しています。PyTorch、TensorFlow、ONNX、TensorFlow Lite、PaddlePaddle、JAX/Flaxなどのモデル形式・フレームワークを挙げています。これらの機能説明は公式READMEの記載であり、ここでは独立した実測結果を示していません。

## 目的・背景

- READMEは、コンピュータビジョン、音声認識、生成AI、自然言語処理などの深層学習推論を最適化し、エッジからクラウドまでの環境で利用するツールキットとして紹介しています。

## 依存関係

- READMEに記載されたPyTorchおよびTensorFlowの変換例では、それぞれのフレームワークを別途importしています。プロジェクト全体の必須依存関係は、添付READMEの記載だけでは特定できません。

## 実行条件

- READMEには `pip install -U openvino` によるインストール例と、`import openvino as ov`、`print(ov.__version__)` による確認例があります。詳細なシステム要件は公式システム要件ページを参照するよう案内されていますが、添付README本文には具体的な要件値はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install -U openvino` でインストールし、Pythonで `ov.convert_model(...)` によりモデルを変換、`ov.Core()` と `core.compile_model(..., 'CPU')` でCPU向けにコンパイルし、戻り値のモデルに入力データを渡して推論します。PyTorch例とTensorFlow例が掲載されています。

## 変更履歴

- 2026-12-26: 初回登録
