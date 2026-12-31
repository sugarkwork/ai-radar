---
name: "LTX-2.3 Distilled INT8 / INT4（FrugalSDCPP）"
genre: "video-gen"
url: "https://huggingface.co/FrugalSDCPP/LTX-2.3-Distilled-INT8-INT4"
model: "FrugalSDCPP/LTX-2.3-Distilled-INT8-INT4"
license: "other"
downloads: 0
likes: 1
created: "2026-12-28"
updated: "2026-12-29"
flags: []
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2138164840200049047"]
fetched_at: "2026-12-31T21:03:54Z"
---

# LTX-2.3 Distilled INT8 / INT4（FrugalSDCPP）

## 出来ること

- LTX-2.3 Distilled 1.1のINT8／INT4重みを使い、テキスト、開始画像、または開始画像と終了画像から音声付き動画を生成するモデルとして掲載されている。モデルカード記載のINT4重みは13.71 GB、INT8重みは23.49 GB。

## 目的・背景

- 配布者は元のBF16重みから量子化したと説明している。これはモデル作者の公式リリースではなく、作者の推奨・承認を受けたものではない。

## 収録ファイル

- INT8およびINT4のsafetensors重みを収録。利用にはGemma 3 12BのINT4またはINT8テキストエンコーダー、LTX-2.3のtext projection、動画VAE、音声VAEが別途必要。空間アップスケーラーは任意。ファイル名と配置先はモデルカード参照。

## 実行条件

- 配布者はFrugalSDCPP 0.3.0以降（WindowsまたはLinux）を案内している。INT4は8 GB GPUと約32 GB RAMが必要との記載。INT8は16 GB以上のGPUと多めのRAMを推奨。カード記載の設定は8 steps、CFG 1、Euler sampler、24 fps。重みはFrugalSDCPPでのみ確認したと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- FrugalSDCPPを入手し、重みと必要なエンコーダー・VAE等をモデルカード記載のmodelsフォルダへ配置して、UIでモデルを選択しStartを押す。カード記載のRTX 5060 8 GB、Core i3-12100F、RAM 64 GB、CUDAでの所要時間は配布者の報告値であり、独立実測ではない。

## 変更履歴

- 2026-12-31: 初回登録
