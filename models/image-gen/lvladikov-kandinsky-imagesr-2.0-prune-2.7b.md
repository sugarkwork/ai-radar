---
name: "Kandinsky-ImageSR-2.0-Prune-2.7B"
genre: "image-gen"
url: "https://huggingface.co/lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B"
model: "lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿にあるSeedVR2との生成時間・画質比較は投稿者の報告であり、独立検証ではない。READMEの比較値も作者の記載で、記載条件はNVIDIA H200・PyTorch・bfloat16。別環境での性能や画質は未確認。"
downloads: 11048
likes: 100
created: "2026-11-29"
updated: "2026-11-30"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/SlipperyGem/status/2129890450177954116"]
fetched_at: "2027-01-02T11:19:33.598713+00:00"
---

# Kandinsky-ImageSR-2.0-Prune-2.7B

## 出来ること

- 配布元の説明では、Kandinsky ImageSR 2.0を枝刈り・追加学習した画像拡張モデル。入力画像の同サイズ補正（×1）と×2・×4拡大に対応し、タイル単位で処理する。配布者はComfyUI向けPyTorchおよびApple MLX用ノードとワークフローも収録していると説明している。

## 目的・背景

- 配布者は、元のKandinsky ImageSR 2.0の構造を小さくし、元モデルの予測などを教師に追加学習して軽量化した派生モデルと説明している。投稿者は個人的な用途でスタイル画像の拡大を比較し、Kandinsky版が速く好みの画質だったと報告している。後者は投稿者の所感・計測報告。

## 収録ファイル

- モデルカードには通常版のsafetensors（約4.26 GB）とint8_convrot版（約2.17 GB）、ComfyUI用ノードおよびワークフローが記載されている。

## 実行条件

- モデルカード記載の利用経路はComfyUIのPyTorchノード（NVIDIA、Apple MPS、CPU）またはApple MLX。FLUX.1 VAEが必要。配布者は通常版・int8版のVRAM目安を示しているが、必要量や速度は環境とワークフローに依存する。ライセンスはMITと表示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのComfyUI手順では、対応ノードをcustom_nodesに配置し、モデルをComfyUI/models/diffusion_models/、FLUX.1のVAEをmodels/vae/に置いて、同梱ワークフローを使う。int8版はint8用ワークフローを選ぶ。×1・×2・×4の倍率やcreativity等の設定は同梱ワークフローで指定する。

## 変更履歴

- 2027-01-02: 初回登録
