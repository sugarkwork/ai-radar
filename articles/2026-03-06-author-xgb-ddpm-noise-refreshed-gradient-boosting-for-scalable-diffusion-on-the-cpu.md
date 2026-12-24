---
name: "XGB-DDPM: Noise-Refreshed Gradient Boosting for Scalable Diffusion on the CPU"
genre: "article"
url: "https://arxiv.org/abs/2603.06904"
published: "2026-03-06"
flags: ["unverified"]
risk_notes: "効率、スケーラビリティ、生成品質、記憶・会員情報漏えいリスクに関する結果は論文著者の報告であり、独立した実測や再現性は確認していない。論文本文は手法の根拠として確認したが、実用上の性能は未検証。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136158647495344287"]
fetched_at: "2026-12-24T18:31:47.339475+00:00"
---

# XGB-DDPM: Noise-Refreshed Gradient Boosting for Scalable Diffusion on the CPU

## テーマ

- CPU上での表形式データ向け拡散モデルに、Gradient-Boosted Decision Trees（GBDT）を使う手法。

## 著者の主張

- 著者らは、boosting roundごとに拡散ノイズを更新し、データセットを多数複製せずに拡散損失の期待値を推定する方法を提案している。数値特徴にはGaussian diffusionとXGBoost回帰器、カテゴリ特徴にはmultinomial diffusionとXGBoost分類器を用いる。論文では効率、大規模データへの拡張性、生成品質などの実験結果を報告しているが、これらは著者による報告である。

## 裏取り・注意点

- 論文本文には、各boosting roundでノイズを再サンプリングして入力とヒストグラムbin割り当てを更新する方法、特徴・timestepごとにモデルを学習する構成、learning rateとboosting roundsの設定方針が記載されている。掲載内容は手法の説明を根拠にしたナレッジであり、実用性能や再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文: https://arxiv.org/html/2603.06904v2

## 変更履歴

- 2026-12-24: 初回登録
