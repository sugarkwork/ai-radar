---
name: "Vidu S3 for ComfyUI（T8star）"
genre: "video-gen"
url: "https://huggingface.co/t8star/Vidu-S3-Comfy"
model: "t8star/Vidu-S3-Comfy"
license: "other"
flags: ["unverified"]
risk_notes: "配布ページ記載の容量・性能値は作者側の案内・単回実測で、独立検証は未確認。Vidu S3の利用条件ではEU・英国・米国・韓国で別途書面許可が必要とされ、T5Gemma等には追加条件が適用される。"
downloads: 0
likes: 21
created: "2026-12-07"
updated: "2026-12-09"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SlipperyGem/status/2130691464409776323"]
fetched_at: "2026-12-28T09:48:24.029891+00:00"
---

# Vidu S3 for ComfyUI（T8star）

## 出来ること

- 作者の配布説明によると、ComfyUIでVidu S3のAvatar（人像と音声駆動）およびEditing（動画編集）を利用するためのノードと、各Mini/Pro量子化モデル、精修モデル、実行用エンコーダー・デコーダーをまとめている。モデルの利用にはVidu S3ライセンスと付属コンポーネントの条件が適用される。

## 目的・背景

- Vidu S3をComfyUIで利用しやすいノード配置とモデル別ファイル構成で提供するコミュニティ配布。配布者は元の量子化チェックポイントを変更していないと説明している。

## 収録ファイル

- 配布ページのv0.3.1案内ではAvatar Mini/Pro、Editing Mini/Proの量子化モデル、実行に必要なコンポーネント、および各モデルの固定版ファイルマニフェストを案内。作者記載の精簡導入容量はAvatar Mini 61.06 GiB、Avatar Pro 119.37 GiB、Editing Mini 44.81 GiB、Editing Pro 104.13 GiB。容量は独立確認していない。

## 実行条件

- 作者のGitHub READMEは、V3ノードに対応したComfyUI、BF16対応NVIDIA GPU、CUDA版PyTorch、互換するTriton、FFmpegを条件として挙げる。Windows用独立アプリも案内される。モデル重みはインストーラーに含まれず、別途用意が必要。T5Gemmaエンコーダー取得にはHugging Faceのアクセス条件への同意が必要と上流READMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの手順ではComfyUIルートでPythonを実行し、`huggingface_hub`の`hf_hub_download`で`manifests/v0.3.1/<model>.txt`を取得、`snapshot_download`に固定revisionとマニフェストのファイル一覧を渡して`models/Vidu-S3`へ保存する。`model`は`avatar-mini`等のマニフェスト名に置き換え、導入後はワークフロー06の`check`で確認する。これは配布者が掲載した手順であり、ここでは実行・検証していない。

## 変更履歴

- 2026-12-28: 初回登録
