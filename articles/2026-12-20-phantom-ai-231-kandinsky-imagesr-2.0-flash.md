---
name: "生成AI研究室(231) Kandinsky ImageSR 2.0 Flash"
genre: "image-gen"
url: "https://make-profit.net/2026/12/20/genai-lab-231-kandinsky-imagesr-2-0-flash-dec-19-one-step-2b-image-super-resolution-4x-mit-bf16-4-3gb-gguf-q8-2-2gb-int8-w4a8-convrot-h100-1024-to-4096-4-58s-vs-7-98s-taef1-0-88s-9x-comfyui-pr-18580-o/"
published: "2026-12-20"
author: "Phantom"
flags: ["unverified"]
risk_notes: "記事執筆者は RTX 5060 Ti 16GB での実測を行っておらず、記載された構成での動作・再現性は未確認。速度はモデル作者の H100 測定値で、TAEF1 への変更は画質にも影響しうる。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2134423869280985394"]
fetched_at: "2026-12-21T15:00:52.797852+00:00"
---

# 生成AI研究室(231) Kandinsky ImageSR 2.0 Flash

## テーマ

- Kandinsky ImageSR 2.0 Flash による静止画の超解像。BF16、GGUF Q8_0、INT8/W4A8 ConvRot の配布と ComfyUI での利用条件を紹介する。

## 著者の主張

- 記事は 2B・1 ステップのモデルと量子化版を紹介し、作者公表の H100 測定値を比較している。著者は RTX 5060 Ti 16GB で BF16 から試し、VAE のタイル復号または TAEF1 を検討し、時間・ピーク VRAM・画質を比較する方針を示す。

## 裏取り・注意点

- 公式 README は 1 ステップ、プロンプト不要、1/2/4 倍の設定を説明する。CUDA 対応 PyTorch と BF16 が必要で、高速な近傍アテンションには対応する NATTEN を使用する。公式例は scripts/run_inference.py に入力・出力・Flash モデル・upscale-factor 4 を指定する。速度は作者によるウォーム実行 3 回の中央値で、ロードと PNG 書き出しを除く。9.02 倍には VAE の変更が含まれる。記事の ComfyUI PR 未マージは記事時点の記述。公式リポジトリには別途 ComfyUI ノードの導入手順がある。実用・再現性は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事 https://make-profit.net/2026/12/20/genai-lab-231-kandinsky-imagesr-2-0-flash-dec-19-one-step-2b-image-super-resolution-4x-mit-bf16-4-3gb-gguf-q8-2-2gb-int8-w4a8-convrot-h100-1024-to-4096-4-58s-vs-7-98s-taef1-0-88s-9x-comfyui-pr-18580-o/
公式 README・測定条件 https://github.com/kandinskylab/kandinsky-image-sr/blob/main/README.md
ComfyUI 手順 https://github.com/kandinskylab/kandinsky-image-sr/blob/main/comfyui/README.md

## 変更履歴

- 2026-12-22: 初回登録
