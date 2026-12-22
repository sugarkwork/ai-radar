---
name: "生成AI研究室(238) Mistral 5 Nano の RTX 5060 Ti 16GB×2 実測"
genre: "article"
url: "https://make-profit.net/2026/12/20/genai-lab-238-mistral-5-nano-nemochonk-95b-a7b-on-rtx-5060-ti-16gb-x2-measured-expert-pruned-gm50-ud-q4-k-xl-29-3gb-55-3-tok-s-vs-unsloth-ud-iq2-xxs-26-8gb-71-4-tok-s-mtp-draft-41-6-tok-s-slower-32k-c/"
published: "2026-12-20"
author: "Phantom"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は独立に未確認。速度と日本語生成の結果は著者の限定的な試行に基づく。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2134543787661869432"]
fetched_at: "2026-12-21T07:47:44.567367+00:00"
---

# 生成AI研究室(238) Mistral 5 Nano の RTX 5060 Ti 16GB×2 実測

## テーマ

- Mistral 5 Nano Preview の量子化版を Windows、RTX 5060 Ti 16GB×2、RAM 64GB、llama.cpp b13494 で比較した記事。起動設定は `-ngl 99 --tensor-split 1,1 -ctk q8_0 -ctv q8_0 -fa on`、文脈長 32,768 と記載。

## 著者の主張

- 著者によると GM50-UD-Q4_K_XL 29.3GB と Unsloth UD-IQ2_XXS 26.8GB はともに全層を GPU に配置でき、生成速度の中央値は約55.3、71.4 tok/s。後者に MTP を追加した条件では約41.6 tok/s。日本語300字指定では思考 High、上限8,192トークンで6回中1回のみ日本語回答が完了したと報告。

## 裏取り・注意点

- 記事には公開日と更新日が表示され、測定条件と表を確認した。速度は異なる3問の中央値で、同一問題の反復測定ではない。MTP の遅延原因は未切り分け。日本語指定の6回は MTP なしの2版の試行であり、別枠の MTP ありでは日本語回答の完了例がある。英訳ではなく英文和訳の成功例も記載されている。Mistral のモデルカードは思考量 Low/High/Max を説明するが、Low で問題が解消するかは記事では未試行。著者の測定値は配布元の保証値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Phantom の記事本文、Mistral の公式モデルカード、Unsloth の GGUF 配布カード。

## 変更履歴

- 2026-12-22: 初回登録
