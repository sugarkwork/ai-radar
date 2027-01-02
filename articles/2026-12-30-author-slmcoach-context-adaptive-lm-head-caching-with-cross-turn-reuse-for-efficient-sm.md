---
name: "SLMCoach: Context-Adaptive LM-Head Caching with Cross-Turn Reuse for Efficient Small Language Model Inference"
genre: "article"
url: "https://arxiv.org/abs/2612.49216"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "99.2%のLM-head footprint削減、51.5%のピークGPUメモリ削減などは論文著者のベンチマーク報告であり、独立実測ではない。投稿文の「Gemma 3 270M」「320 MiBから2.5 MiB」「74.56% prefix agreement」という個別の条件・数値は、確認したarXiv要約には記載がないため本文では著者報告の要約値と区別する。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/crazyMLguy/status/2139203283390812621"]
fetched_at: "2027-01-02T12:33:43.131986+00:00"
---

# SLMCoach: Context-Adaptive LM-Head Caching with Cross-Turn Reuse for Efficient Small Language Model Inference

## テーマ

- 小型言語モデルの推論で、語彙に依存する出力層（LM-head）のメモリ使用量とデータ転送を抑えるため、会話ターンをまたいでLM-headの行をキャッシュする手法。

## 著者の主張

- 著者らは、対話の文脈を利用して再利用可能性の高いLM-head行を保持し、予算内でキャッシュを更新するSLMCoachを提案している。著者らの要約によると、マルチターン対話ベンチマークでLM-head footprintを99.2%、ピークGPUメモリを51.5%削減し、full-head推論に対する応答忠実度を保った。また、応答忠実度を揃えた条件で、クエリごとに独立して読み込む方式と比べLM-headデータ移動を7.5倍削減したと報告している。

## 裏取り・注意点

- arXiv掲載の著者提出論文に手法と実験結果の要約がある。ここに記載した改善値は論文著者の実験報告で、独立検証済みの実測値ではない。X投稿にあるGemma 3 270Mでの320 MiBから2.5 MiBという比較および74.56% prefix agreementは、確認したarXiv要約の記述だけでは個別条件まで照合できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2612.49216

## 変更履歴

- 2027-01-02: 初回登録
