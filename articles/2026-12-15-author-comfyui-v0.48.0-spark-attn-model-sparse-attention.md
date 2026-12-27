---
name: "ComfyUI v0.48.0のSpark-AttnとModel Sparse Attentionの設定・注意点"
genre: "article"
url: "https://x.com/Phantom_202601/status/2131148887847248322"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "記事は特定GPUでの速度・画質を実測したものではなく、設定手順の実用性や再現性も独立確認されていない。効果は環境・モデル・入力長に依存し、短い入力ではDense Attentionの方が速い場合がある。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131148887847248322"]
fetched_at: "2026-12-27T22:51:05.355372+00:00"
---

# ComfyUI v0.48.0のSpark-AttnとModel Sparse Attentionの設定・注意点

## テーマ

- ComfyUI v0.48.0で利用できるModel Sparse AttentionのSpark-Attnを中心に、導入位置、設定値、方式選択、トラブル時の確認点を説明する記事。

## 著者の主張

- 著者は、Model LoaderとSampler/Guiderの間にModel Sparse Attentionを挿入し、Spark-Attnを選ぶ基本手順を案内している。keep_percentやmin_tokensなどの意味、sla・vsaのモデル条件、同一条件で速度と出力差を比較する方法も説明している。速度向上を保証する内容ではなく、GPU別の実測記事ではないと明記している。

## 裏取り・注意点

- ComfyUI公式v0.48.0リリースノートは、NVIDIA・AMD向けSpark attentionをModel Sparse Attentionノードから使えると記載。公式ノード文書は、短い系列ではDense Attentionが通常速いこと、min_tokensの既定値が12288であること、slaは対応学習済み重みを要すること、vsaはVSA学習済み重みを要することを説明している。これらは公式資料の機能説明であり、記事の手順を特定環境で独立検証した結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://note.com/rossy_laboratory/n/ned176c7d1eea
ComfyUI公式リリースノート: https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0
ComfyUI公式Model Sparse Attentionノード文書: https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BlockSparseAttention/en.md

## 変更履歴

- 2026-12-27: 初回登録
