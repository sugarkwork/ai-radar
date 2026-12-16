---
name: "Segment Anything (SAM)"
genre: "image-gen"
url: "https://github.com/facebookresearch/segment-anything"
repo: "facebookresearch/segment-anything"
license: "Apache-2.0"
stars: 55253
language: "Jupyter Notebook"
created: "2023-03-23"
updated: "2024-09-18"
forks: 6420
open_issues: 608
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 18751
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:05:03.483625+00:00"
---

# Segment Anything (SAM)

## 出来ること

- 画像内の対象を点や矩形などの入力プロンプトに基づいてマスク化できます。入力プロンプトなしで画像内の全対象のマスクを生成する方法や、コマンドラインから画像またはフォルダーを処理する方法もREADMEに記載されています。

## 目的・背景

- 画像内の対象をプロンプト可能な方法で分割する基盤モデルとして紹介されています。READMEによると、SAMは1,100万枚の画像と11億個のマスクを含むデータセットで学習され、さまざまな分割タスクでゼロショット性能を示すとされています。これはREADME記載の説明であり、独立した性能検証ではありません。

## 依存関係

- Python 3.8以上、PyTorch 1.7以上、TorchVision 0.8以上が必要です。CUDA対応のPyTorchとTorchVisionの導入が強く推奨されています。マスク後処理、COCO形式での保存、ノートブック例、ONNX形式へのエクスポートには、用途に応じてopencv-python、pycocotools、matplotlib、onnxruntime、onnxが必要です。

## 実行条件

- 利用前にモデルチェックポイントを取得し、モデル種別とチェックポイントのパスを指定して初期化します。READMEにはViT-H、ViT-L、ViT-Bのチェックポイントが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをインストールし、モデルチェックポイントを取得してから、`sam_model_registry["<model_type>"](checkpoint="<path/to/checkpoint>")`でモデルを初期化するものです。入力画像を`SamPredictor`に渡して`set_image`を呼び、`predict(<input_prompts>)`でマスクを得る例が掲載されています。マスクを自動生成する場合は`SamAutomaticMaskGenerator(sam)`を作成し、`generate(<your_image>)`を呼びます。

## 変更履歴

- 2026-12-16: 初回登録
