---
name: "VGGT: Visual Geometry Grounded Transformer"
genre: "3d-motion"
url: "https://github.com/facebookresearch/vggt"
repo: "facebookresearch/vggt"
license: "unknown"
stars: 14783
language: "Python"
created: "2025-02-18"
updated: "2026-05-19"
forks: 1582
open_issues: 291
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 66510
archived: false
flags: ["unverified"]
risk_notes: "投稿文にある「純Rust」「WebGPU」「スマートフォン動画からBlender用のwatertight meshまで」という説明は、対象リポジトリのREADMEでは確認できません。READMEはVGGTをPythonのニューラルネットワークとして説明しており、記載された手順の実用性や再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/kenonews/status/2132991921714823341"]
fetched_at: "2026-12-17T02:38:47.733861+00:00"
---

# VGGT: Visual Geometry Grounded Transformer

## 出来ること

- 公式READMEによると、VGGTは1枚から数百枚のシーン画像を入力し、カメラの外部・内部パラメータ、点マップ、深度マップ、3D点トラックを推定するフィードフォワード型ニューラルネットワークです。READMEは推定が数秒以内と説明しています。

## 目的・背景

- VGGTはVisual Geometry Grounded Transformer（CVPR 2025）として紹介されています。

## 依存関係

- READMEのQuick Startではtorch、torchvision、numpy、Pillow、huggingface_hubを依存関係として挙げ、requirements.txtからのインストール手順を示しています。

## 実行条件

- READMEの例はCUDAが利用可能ならCUDA、そうでなければCPUを選びます。Ampere GPU（Compute Capability 8.0以上）ではbfloat16を使い、それ以外ではfloat16を選ぶ例です。初回実行時にHugging Faceからモデル重みをダウンロードすると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、`pip install -r requirements.txt`を実行します。Pythonコードで`VGGT.from_pretrained("facebook/VGGT-1B")`からモデルを読み込み、`load_and_preprocess_images`で画像を読み込んで、`predictions = model(images)`で推定します。

## 変更履歴

- 2026-12-17: 初回登録
