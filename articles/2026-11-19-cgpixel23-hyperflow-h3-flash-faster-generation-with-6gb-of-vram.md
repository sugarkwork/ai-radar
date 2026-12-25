---
name: "HyperFlow H3 Flash Faster Generation with 6GB of Vram"
genre: "video-gen"
url: "https://www.reddit.com/r/comfyui/comments/1y0antl/hyperflow_h3_flash_faster_generation_with_6gb_of/"
published: "2026-11-19"
author: "cgpixel23"
flags: ["unverified"]
risk_notes: "6GB環境のGPU型番、システムRAM、比較元の設定、動画の長さは投稿本文に明記されていない。約20分という報告の再現条件は不明。モデル重みにはMiniMax H3独自の利用条件があり、コードのGPL-3.0とは異なる。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2123561013228511338"]
fetched_at: "2026-12-25T06:47:02.524799+00:00"
---

# HyperFlow H3 Flash Faster Generation with 6GB of Vram

## テーマ

- ComfyUIでHyperFlow H3 Flashを使う低VRAM向け動画生成構成。投稿では6ステップ生成、Sol-Attn sparse attention、SelfLift sampler、RelayVSRによる最終アップスケールを紹介し、モデル、カスタムノード、ワークフローへのリンクを掲載している。

## 著者の主張

- 著者は6GB VRAM環境で約0.7メガピクセルの生成に約20分かかり、以前の構成の約2倍の速度だったと報告。LoRAなしの6ステップ生成を評価する一方、遠距離の顔が歪む場合があると述べている。これらは著者の報告。

## 裏取り・注意点

- 公式ノードREADMEではComfyUI 0.43.0以上のMiniMax H3対応ビルドを要求。GGUF利用時はComfyUI-GGUFも必要で、INT8 safetensorsでは不要。HyperFlow SigmasはCFG 1.0で4・6・8ステップを提供し、既定は6ステップ。テンプレートはWorkflow > Browse Templatesから選択できる。投稿者がリンクしたINT8ノードは非公式で、READMEの速度比較はRTX 5090、1344×768、124フレーム、6ステップという別条件。6GBでの速度を裏付ける独立実測としては扱えない。公式READMEによるとモデルライセンスはEU、英国、韓国、米国でMiniMaxの事前許可を必要とする。ワークフローの実用性・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Reddit原投稿](https://www.reddit.com/r/comfyui/comments/1y0antl/hyperflow_h3_flash_faster_generation_with_6gb_of/) · [公式ComfyUIノードREADME](https://github.com/Video-Rebirth/ComfyUI-HyperFlow-Flash) · [非公式INT8ノードREADME](https://github.com/BennyDaBall930/comfyui_hyperflow_int8_nodes) · [投稿者が紹介したINT8モデル配布ページ](https://huggingface.co/BennyDaBall/HyperFlow-H3-Flash-INT8-ComfyUI)

## 変更履歴

- 2026-12-25: 初回登録
