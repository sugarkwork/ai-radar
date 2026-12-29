---
name: "生成AI研究室(128) H3Remover——MiniMax H3を「消す」道具に。基盤を凍結し、強化学習のLoRAでマスクの物体を影・反射ごと消す"
genre: "article"
url: "https://make-profit.net/2026/11/26/genai-lab-128-h3remover-video-object-removal-minimax-h3-base-ref2va-frozen-rl-lora-rank16-diffusionart-no-paired-data-depth-geometry-appearance-rewards-hpsv3-960x544-124f-50-steps-sam-3-1-pi4-arxiv-26/"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "unverified：記事執筆者は実機で未検証と明記しており、記事記載の推論手順や動作条件の再現性は未確認。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Phantom_202601/status/2125688881718952190"]
fetched_at: "2026-12-29T01:52:29.465150+00:00"
---

# 生成AI研究室(128) H3Remover——MiniMax H3を「消す」道具に。基盤を凍結し、強化学習のLoRAでマスクの物体を影・反射ごと消す

## テーマ

- MiniMax-H3 Base Ref2VAを基盤とする動画のマスク指定物体除去手法H3Removerと、記事に記載された推論手順・環境要件を紹介する。

## 著者の主張

- 記事は、基盤を凍結してrank16・alpha16のLoRAをDiffusionARTで最適化し、対象除去、背景幾何、見た目、HPSv3の4種類の報酬を使うと説明する。入力動画とマスク動画を使う推論例、Linux・NVIDIA・FFmpegなどの環境、固定出力仕様や自動マスク経路も記載している。影・反射等も除去するという効果や実行条件は、記事が紹介する作者側資料の説明であり、独立検証済みの結果ではない。

## 裏取り・注意点

- 論文要旨は、MiniMax-H3 Base Ref2VAを使い、対になる物体除去済み動画なしで学習し、対象の深度変化・背景の相対深度・保護領域のRGB・凍結HPSv3を報酬に使い、バックボーンを凍結してLoRAを最適化する構成を説明している。記事はGitHub README、推論ガイド等を参照したと記載するが、この記事の手順・環境・出力値をここで独立に実行確認したものではない。記事自身も実機未検証としており、VRAM下限は提示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（2026-11-26公開）: https://make-profit.net/2026/11/26/genai-lab-128-h3remover-video-object-removal-minimax-h3-base-ref2va-frozen-rl-lora-rank16-diffusionart-no-paired-data-depth-geometry-appearance-rewards-hpsv3-960x544-124f-50-steps-sam-3-1-pi4-arxiv-26/\n論文一次資料: https://arxiv.org/abs/2611.24633

## 変更履歴

- 2026-12-29: 初回登録
