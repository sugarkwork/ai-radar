---
name: "Scaling Laws for Looped Mixture of Experts"
genre: "article"
url: "https://arxiv.org/abs/2609.40316"
published: "2026-09-30"
flags: ["unverified"]
risk_notes: "論文の性能・効率に関する記述は著者らの報告であり、独立検証済みとは確認できない。実用時の再現性も未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/alfredplpl/status/2135059898669146572"]
fetched_at: "2026-12-21T18:34:33.968957+00:00"
---

# Scaling Laws for Looped Mixture of Experts

## テーマ

- ループ型Transformerの反復計算とMixture-of-Experts（MoE）の疎性を組み合わせたモデルについて、モデル規模・データ量も含めて損失や効率を見積もるスケーリング則を扱う研究論文。

## 著者の主張

- 著者らは、反復と疎性を同時に扱う「Loop Scaling Laws」を提案し、held-out lossを既存の代替手法より正確に予測したと報告している。また、推論評価では疎性による約3倍のactive-parameter効率、反復による約2倍のtotal-parameter効率を報告し、学習計算量を揃えた大規模設定でもスケーリング則から選んだループ型MoEの結果を示している。これらは論文中の著者らの報告である。

## 裏取り・注意点

- arXivの論文ページで、タイトル、著者、要旨、投稿日を確認した。評価結果の独立再現や実用上の再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2609.40316

## 変更履歴

- 2026-12-22: 初回登録
