---
name: "MiniMax-H3-Image-WarpBit-T2.5"
genre: "image-gen"
url: "https://huggingface.co/Jugan1996/MiniMax-H3-Image-WarpBit-T2.5"
model: "Jugan1996/MiniMax-H3-Image-WarpBit-T2.5"
license: "apache-2.0"
downloads: 66
likes: 1
created: "2026-12-14"
updated: "2026-12-17"
flags: ["unverified"]
risk_notes: "モデルカードのライセンス表示はApache-2.0だが、本文ではモデル重みは上流ライセンスに従うとしており、重みの適用条件をこのページだけでは特定できない。WarpBitランタイムとCUDAカーネルはAGPL-3.0または商用ライセンスと記載。RTX 3060でのVRAM・速度等は配布者の計測報告で、独立検証は未確認。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/sep_is_heim/status/2132959547530903573"]
fetched_at: "2026-12-26T07:28:48.092553+00:00"
---

# MiniMax-H3-Image-WarpBit-T2.5

## 出来ること

- MiniMax-H3-Imageの画像生成用DiTを量子化したモデルを配布。モデルカードは、Diffusersの`DiffusionPipeline.from_pretrained`を使う生成例を掲載している。

## 目的・背景

- 配布者は、MiniMax-H3-ImageのDiTを小さくし、RTX 3060 12GBでオフロードなしの実行を目指す構成として説明している。重みの圧縮率やVRAM使用量などは配布者の報告値。

## 収録ファイル

- Hugging Faceのモデルリポジトリに量子化済みtransformer重みを含む配布物がある。モデルカードによると、テキストエンコーダーとVAEは量子化対象外で、上流の`MiniMaxAI/MiniMax-H3-Image`から読み込む。

## 実行条件

- モデルカードにはDiffusersの利用例とWarpBitランタイムのビルド手順がある。配布者はRTX 3060 12GBでの動作・VRAM値を報告しているが、独立した実機検証は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick Startでは、WarpBitリポジトリを取得して`pip install --no-build-isolation -e .`と`warpbit build`を実行し、Hugging Face CLIで本モデルを取得する手順を掲載。Python例では`MiniMaxH3ImageTransformer2DModel`とWarpBitの`load_warpbit_dit_into_module`を使ってtransformerを読み込む。簡易例としてDiffusersの`DiffusionPipeline.from_pretrained`も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
