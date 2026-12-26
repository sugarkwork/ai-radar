---
name: "MiniMax H3 Temporal Upscaler v2.0の仕組みとComfyUI導入手順"
genre: "article"
url: "https://make-profit.net/2026/12/15/genai-lab-204-minimax-h3-temporal-upscaler-v2-0-dec-14-de-smear-de-rope-4x-temporal-latent-upscaler-fixes-fast-motion-ghost-trails-from-h3-vae-4x-time-compression-in-latent-space-comfyui-node-pack-3-w/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "処理方式の効果、性能値、画質改善は記事が整理する作者README等の主張で、独立検証は確認できていない。重みは記事記載でCC-BY-NC-4.0。ノードパック自体のライセンスは記事上で明記なし。実用性・再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132956619034227139"]
fetched_at: "2026-12-26T07:29:39.106860+00:00"
---

# MiniMax H3 Temporal Upscaler v2.0の仕組みとComfyUI導入手順

## テーマ

- MiniMax H3の動画で生じる速い動きの残像を対象に、潜在空間で動きの区間を判定し、区間ごとに時間方向へ拡張して再処理するComfyUIノードパックの解説。記事は作者READMEの説明をもとに、仕組み、3つのワークフロー、導入方法を整理している。

## 著者の主張

- 記事が紹介する作者の手順は、(1) Pass-1の潜在から17フレーム区画ごとの動きを採点し、静かな区画は1x、中程度は2x、速い区画は3x、激しい区画は4xに分類、(2) 動きのある区画を時間方向に伸長し、音声も同じ時間軸に合わせる、(3) 動き区画と前後の区画を切り出してPass 2を2 step実行し、元の映像に戻す、(4) 任意で空間アップスケールを行い、(5) VAEで復号する、というもの。導入手順として、ノードパックをComfyUI/custom_nodes/に配置し、重みをh3_temporal_models/へ置き、必要に応じて空間アップスケーラとVAEを配置してComfyUIを再起動する方法を記載。3ワークフローの依存関係も説明し、RTX 4060 8GBで3秒・768pの所要時間を作者値として約90〜240秒と紹介している。これらの機能・効果・所要時間は記事が伝える作者側の説明であり、独立実測ではない。

## 裏取り・注意点

- 記事本文は2026-12-18付で、本文中に作者READMEを整理した旨とGitHubリポジトリ、Hugging Faceの重み配布先を示す。記事自身は未検証と明記している。重みのライセンスは記事記載でCC-BY-NC-4.0、ノードパックのライセンスは記事上で明記なし。性能・画質改善の独立確認は記事からは得られず、実用性・再現性も未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文](https://make-profit.net/2026/12/15/genai-lab-204-minimax-h3-temporal-upscaler-v2-0-dec-14-de-smear-de-rope-4x-temporal-latent-upscaler-fixes-fast-motion-ghost-trails-from-h3-vae-4x-time-compression-in-latent-space-comfyui-node-pack-3-w/)
[記事が示す作者GitHubリポジトリ](https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler)
[記事が示す重み配布先](https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x)

## 変更履歴

- 2026-12-26: 初回登録
