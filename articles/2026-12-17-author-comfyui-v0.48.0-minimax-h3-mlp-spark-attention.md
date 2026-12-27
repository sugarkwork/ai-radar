---
name: "ComfyUI v0.48.0のMiniMax H3関連変更を差分で解説：MLP分割、Spark Attention、長尺の順次サンプリング"
genre: "article"
url: "https://make-profit.net/2026/12/11/genai-lab-179-comfyui-v0-48-0-minimax-h3-changes-mlp-chunking-8192-tokens-peak-vram-reduction-spark-attn-training-free-sparse-attention-amd-sink-conditioning-text-and-audio-references-sparse-context-w/"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2131149092403474926"]
fetched_at: "2026-12-27T22:57:29.715379+00:00"
---

# ComfyUI v0.48.0のMiniMax H3関連変更を差分で解説：MLP分割、Spark Attention、長尺の順次サンプリング

## テーマ

- ComfyUI v0.48.0で追加・変更されたMiniMax H3関連機能を、v0.47.0からのソース差分をもとに整理した技術解説。MLPのチャンク処理、Spark Attention、参照入力に対する疎な注意、長尺向けContext Windows設定などを扱う。

## 著者の主張

- 著者は、入力が8,192トークンを超える場合にDiTのMLPを分割して順次計算する変更、Model Sparse Attentionで選べるspark-attn方式、`sink_conditioning`の`text_and_audio`設定、Context Windowsノードの`sequential_steps`と`carry_frames`を説明している。また、長尺生成の継ぎ目やメモリ使用に役立つ可能性を述べている。これらの効果や速度上の見込みは著者の解釈・説明として扱う。

## 裏取り・注意点

- ComfyUI公式v0.48.0リリースはNVIDIA/AMD両対応のSpark attentionとModel Sparse Attentionノードを案内している。公式PRにはMiniMax-H3のMLPチャンク処理、参照動画のContext Windows分割、順次ウィンドウサンプリングの変更がある。記事はソース差分を解説するナレッジ記事として採用。著者は記事公開時点でComfyUI 0.47を使用中で、記載内容を実機検証していないと明記しているため、実用上の効果や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日：[Make Profit・生成AI研究室(179)](https://make-profit.net/2026/12/11/genai-lab-179-comfyui-v0-48-0-minimax-h3-changes-mlp-chunking-8192-tokens-peak-vram-reduction-spark-attn-training-free-sparse-attention-amd-sink-conditioning-text-and-audio-references-sparse-context-w/)
公式資料：[ComfyUI v0.48.0リリース](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)、[MLPピークVRAM削減PR #18298](https://github.com/Comfy-Org/ComfyUI/pull/18298)、[参照動画のContext Windows分割PR #17989](https://github.com/Comfy-Org/ComfyUI/pull/17989)、[順次ウィンドウサンプリングPR #17993](https://github.com/Comfy-Org/ComfyUI/pull/17993)

## 変更履歴

- 2026-12-27: 初回登録
