---
name: "生成AI研究室(230) Mistral 5 Nano を 32GB で——専門家を半分に削った GGUF と低ビット量子化"
genre: "article"
url: "https://make-profit.net/2026/12/20/genai-lab-230-mistral-5-nano-nemochonk-on-32gb-gpu-expert-pruned-gguf-29-3gb-256-of-512-experts-dec-19-vs-unsloth-ud-iq2-xxs-26-8gb-ggml-org-official-gguf-mxfp4-53-4gb-q2-k-44-2gb-mtp-draft-llama-cpp/"
published: "2026-12-20"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2134421285690327203"]
fetched_at: "2026-12-21T15:00:58.865187+00:00"
---

# 生成AI研究室(230) Mistral 5 Nano を 32GB で——専門家を半分に削った GGUF と低ビット量子化

## テーマ

- Mistral 5 Nano Preview のローカル推論に向け、専門家削減版、低ビット量子化版、ggml-org 配布版を比較する記事。

## 著者の主張

- 著者は anik-jha の専門家 512→256 の GGUF を 29.3GB、unsloth の UD-IQ2_XXS を 26.8GB と紹介。専門家削減版の 32K 文脈で GPU 29.2GB、コード問題 21/25 は配布者の報告として掲載している。16GB×2 で両版を試し、収まらなければ RAM・NVMe 併用を検討する計画を示す。比較項目は生成速度、VRAM、RAM、プロンプト処理速度、同一問題での回答。MTP の有無も比較し、画像入力では mmproj を CPU に置く案を示す。

## 裏取り・注意点

- 配布者のモデルカードには専門家削減の説明と llama.cpp の起動例がある。21/25 は小標本の配布者報告で、一般的な精度を示すものではない。記事の追記は 16GB×2 で両版が 32K 文脈に収まったと報告し、別記事へのリンクを掲載している。単一 GPU の配布者計測と複数 GPU の著者計測は条件が異なる。日本語文章や知識問答への影響は元の削減評価からは判断できない。実用性・再現性は独立には未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [対象記事](https://make-profit.net/2026/12/20/genai-lab-230-mistral-5-nano-nemochonk-on-32gb-gpu-expert-pruned-gguf-29-3gb-256-of-512-experts-dec-19-vs-unsloth-ud-iq2-xxs-26-8gb-ggml-org-official-gguf-mxfp4-53-4gb-q2-k-44-2gb-mtp-draft-llama-cpp/) · [anik-jha](https://huggingface.co/anik-jha/NemoChonk-Nano-95B-A7B-Preview-32GB-GGUF) · [unsloth](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) · [ggml-org GGUF](https://huggingface.co/ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF) · [llama.cpp](https://github.com/ggml-org/llama.cpp)

## 変更履歴

- 2026-12-22: 初回登録
