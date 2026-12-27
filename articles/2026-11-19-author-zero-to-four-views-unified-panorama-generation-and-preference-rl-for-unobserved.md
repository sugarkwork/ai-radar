---
name: "Zero to Four Views: Unified Panorama Generation and Preference RL for Unobserved Regions"
genre: "article"
url: "https://arxiv.org/html/2611.25389v1"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "モデルの配布や独立した実機検証は、この論文ページでは確認していない。論文中の評価結果は著者らの実験報告であり、再現性や実用上の効果は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124480515495612453"]
fetched_at: "2026-12-27T01:27:16.234458+00:00"
---

# Zero to Four Views: Unified Panorama Generation and Preference RL for Unobserved Regions

## テーマ

- キャプションと同じ視点から撮影した0〜4枚の透視画像を条件に、全周パノラマを生成する研究。入力で覆われない領域を対象にした選好最適化手法 UR-GRPO も提案している。

## 著者の主張

- 著者らは、1枚入力時にLaval Indoorで既存手法を上回り、SUN360の屋内サブセットでは結果が混在したと報告している。また第2段階の最適化で、すべての入力枚数において結果が改善したと述べる。これらは論文著者による実験報告。

## 裏取り・注意点

- 論文本文には具体的な手順がある。第1段階ではFLUX.1-devを教師あり微調整し、入力画像をVAEでトークン化してカメラスロットIDとともに連結する。第2段階では候補パノラマを生成し、未観測領域周辺のクロップを視覚言語モデルでペア比較して選好を得て、GRPOでLoRAアダプターを更新する。任意のカメラ方向を位置エンコーディングに含める変種も記載。ここに記した手順・仕様は論文の説明に基づく。著者らの評価条件ではSUN360に過去論文と異なる屋内データセットを使い、過去の公開数値とは直接比較できないと明記している。モデル配布および独立再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文（arXiv HTML、v1）。公開日表示: 2026-11-19。 https://arxiv.org/html/2611.25389v1

## 変更履歴

- 2026-12-27: 初回登録
