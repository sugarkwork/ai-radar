---
name: "生成AI研究室(231) Kandinsky ImageSR 2.0 Flash"
genre: "image-gen"
url: "https://x.com/Phantom_202601/status/2134424128669225310"
published: "2026-12-20"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2134424128669225310"]
fetched_at: "2026-12-21T14:54:21.105684+00:00"
---

# 生成AI研究室(231) Kandinsky ImageSR 2.0 Flash

## テーマ

- 画像超解像モデル Kandinsky ImageSR 2.0 Flash の配布形式、速度比較、ComfyUI 導入条件を整理した記事。公式 README では ×1・×2・×4、Creativity 0〜8 を案内。

## 著者の主張

- 記事は H100 での 1024²→4096² の作者公表値として、元 4B 7.98 秒、Flash 4.58 秒、Flash＋TAEF1 0.88 秒を紹介。RTX 5060 Ti 16GB で BF16 から試し、TAEF1 併用時の時間・ピーク VRAM・画質を比較する計画を示す。記事執筆者の実測値は未掲載。

## 裏取り・注意点

- 公式 README は CUDA/BF16 環境での Flash 実行例と、NATTEN がない場合の低速な PyTorch 経路を説明。ComfyUI の公式カスタムノードでは CUDA GPU と対応する Diffusers が必要。PR #18580 は確認時点で Open。GGUF は PR の対象外。PR の 0.99997 以上は合成入力での速度予測のコサイン類似度で、画質の保証ではない。記事の「同じ4枚の中央値」に対し公式 README はウォームアップ後3回の中央値と記載。TAEF1 は両 VAE 段階を置換し、色や質感が変わり得る。16GB 環境での動作・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事 https://make-profit.net/2026/12/20/genai-lab-231-kandinsky-imagesr-2-0-flash-dec-19-one-step-2b-image-super-resolution-4x-mit-bf16-4-3gb-gguf-q8-2-2gb-int8-w4a8-convrot-h100-1024-to-4096-4-58s-vs-7-98s-taef1-0-88s-9x-comfyui-pr-18580-o/ 公式 README https://github.com/kandinskylab/kandinsky-image-sr/blob/main/README.md ComfyUI 手順 https://github.com/kandinskylab/kandinsky-image-sr/blob/main/comfyui/README.md PR https://github.com/Comfy-Org/ComfyUI/pull/18580

## 変更履歴

- 2026-12-22: 初回登録
