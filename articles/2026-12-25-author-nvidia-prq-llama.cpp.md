---
name: "NVIDIA PRQの低ビット重み形式とllama.cpp対応を調べた投稿"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1ytkuxg/nvidia_is_adding_1_to_35_bit_weight_formats_to/"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "Nemotronの対象モデルは一次資料で特定されていない。速度・精度の数値は論文著者らの報告で、投稿者による再現ではない。投稿内のモデル容量見積もりも投稿者の推定。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2136705952795574512"]
fetched_at: "2026-12-26T09:54:14.469977+00:00"
---

# NVIDIA PRQの低ビット重み形式とllama.cpp対応を調べた投稿

## テーマ

- NVIDIAの疑似乱数ベース量子化方式PRQと、llama.cppへのPRQ重み形式追加提案を調査した投稿。重みを短いシードとして保存し、推論時にPRNGでFP4値へ復元する仕組み、論文の評価結果、未マージの実装状況をまとめている。

## 著者の主張

- 投稿者は、PRQ2では16 bitのシードから8個のFP4値を復元すると説明。論文の6モデル平均としてBF16 75.4、PRQ3 74.7、IQ3_XXS 74.0、PRQ2 70.6、IQ2_XXS 59.9を紹介し、1 bitで良好な結果を得るには追加学習が必要だったと述べる。対象モデルの推定や容量見積もりは投稿者自身の推測として区別している。

## 裏取り・注意点

- 論文はPRQを疑似乱数シードからFP4値を生成する方式として説明し、DGX SparkでNVFP4比最大38%の生成スループット向上を報告している。llama.cppのPR #34992はPRQ形式を提案中で、本文にはNVIDIA ModelOptで量子化し、llama.cpp側は読み込み専用と記載されている。投稿時点でPRは未マージ。投稿者は実行・実測していないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿: https://www.reddit.com/r/LocalLLaMA/comments/1ytkuxg/nvidia_is_adding_1_to_35_bit_weight_formats_to/
論文: https://arxiv.org/abs/2612.11878
llama.cpp PR #34992: https://github.com/ggml-org/llama.cpp/pull/34992

## 変更履歴

- 2026-12-26: 初回登録
