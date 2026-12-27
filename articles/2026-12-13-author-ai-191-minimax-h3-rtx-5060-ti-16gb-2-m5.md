---
name: "生成AI研究室(191)：MiniMax H3の新顔をRTX 5060 Ti 16GB×2／M5環境で選び、比較する手順"
genre: "article"
url: "https://make-profit.net/2026/12/13/genai-lab-191-how-to-apply-this-weeks-h3-releases-to-our-rigs-rtx-5060-ti-16gb-x2-64gb-ram-and-m5-mac-tela-0-5-20-h3-pro-mie-tela-doperef-steppe-realita-mlx-nodes-ideogram-4-6-order-and-measurement-co/"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "記事内のVRAM適合性、速度・品質への期待、作者や第三者の実測値は記事での記述として扱う。この記事自体の手順・比較条件について独立した再現確認はない。DopeRefの配布者はComfyUIでのロード条件を示しているが、記事にある全機材・設定での動作を裏付けるものではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131926727089897679"]
fetched_at: "2026-12-27T06:22:59.864669+00:00"
---

# 生成AI研究室(191)：MiniMax H3の新顔をRTX 5060 Ti 16GB×2／M5環境で選び、比較する手順

## テーマ

- MiniMax H3の派生モデルや周辺ツールを、筆者のRTX 5060 Ti 16GB×2・RAM 64GBのWindows/ComfyUI環境とM5 MacBook Proでどう試すかを整理する。筆者は「16GBに載るか」「課題に効く見込みがあるか」「既存結果と比較できるか」で候補を分類している。

## 著者の主張

- 筆者は、同じseed・参照素材・プロンプトで時間と生成結果を別々に比較し、速度向上と出力変化を混同しないよう提案する。導入順はAnyFlow 2.0の公式修正版との照合、H3 Proのdense int8、DopeRef LoRA、telaのControlNet、RealitaとIdeogramの試行、MacのMLXノード。DopeRefはまず20 stepでRef2VA本体と比較し、H3 Proの疎attentionと既存のModel Sparse Attentionを重ねない案を記載。これらは筆者の選定・期待・試験計画であり、記事内で結果が確定したという意味ではない。

## 裏取り・注意点

- 記事には比較手順と設定候補が具体的に記載されており、記事自体が手順の出典となる。MiniMax公式資料はH3のFL2VA/Ref2VAの入力方式や、Ref2VAの画像・動画・音声参照条件を説明している。DopeRef配布者のモデルカードは、LoRAをpruned FL2VAに組み込み、ComfyUI標準のLoraLoaderModelOnlyをstrength_model=1.0で使う手順を記載し、pruned FL2VAが必要としている。配布者が示す比較や記事中の速度・VRAM・品質評価は独立実測として確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日・手順・筆者の記述）：https://make-profit.net/2026/12/13/genai-lab-191-how-to-apply-this-weeks-h3-releases-to-our-rigs-rtx-5060-ti-16gb-x2-64gb-ram-and-m5-mac-tela-0-5-20-h3-pro-mie-tela-doperef-steppe-realita-mlx-nodes-ideogram-4-6-order-and-measurement-co/
MiniMax公式H3資料：https://www.minimax.io/news/minimax-h3-open-source
DopeRef配布者のモデルカード：https://huggingface.co/CCP6/DopeRef

## 変更履歴

- 2026-12-27: 初回登録
