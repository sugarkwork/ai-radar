---
name: "MOSS-Image-SFT Mini Turbo LoRAs"
genre: "image-gen"
url: "https://huggingface.co/PotatoForge/moss-image-sft-mini-turbo-loras"
model: "PotatoForge/moss-image-sft-mini-turbo-loras"
license: "apache-2.0"
downloads: 0
likes: 51
created: "2026-12-08"
updated: "2026-12-22"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2131920047073370150"]
fetched_at: "2026-12-27T06:27:44Z"
---

# MOSS-Image-SFT Mini Turbo LoRAs

## 出来ること

- MOSS-Image-SFT向けTurbo LoRAのrank 1／rank 4版を配布。作者は元LoRAをSVDで低rank化したものと説明している。モデルカードには3・4・8 step版などのファイルと設定が掲載されている。

## 目的・背景

- 作者は、ファイルサイズを抑えつつ元版に近い生成を目指したと説明。比較数値は作者が記載した限定条件での報告で、独立評価ではない。

## 収録ファイル

- 基本系列は3・4・8 step向けにrank 1／rank 4のfp32およびbf16版を案内。別系列のlvladikov 4 step版は4チェックポイントそれぞれにrank 1／rank 4のfp32・bf16版、kefallrain 8 step版はrank 4 bf16のみ。ファイルサイズと配布リンクはモデルカードを参照。

## 実行条件

- 基本系列の設定は、ファイルに合うstep数、CFG 1、LoRA strength 1.0、er_sde／simple、832×1248。4 stepではeuler／simpleも可。作者はMOSS-Image-SFT INT8 ConvRotでテストしたと記載し、MOSS-Image Baseおよびfine-tuneは未テスト。lvladikov版とkefallrain版には個別設定があるため、各記載を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードではComfyUIのLoRA loaderで読み込める形式と説明。使うstep数に合うMiniファイルを選び、元のTurbo LoRAと同時には使わない。rank 1で足りるかは用途ごとに自身の画像で比較する。

## 変更履歴

- 2026-12-27: 初回登録
