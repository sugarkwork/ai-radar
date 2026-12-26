---
name: "Agentic inference capacity grew 4.6× in a year, versus 2.6× for compute capacity"
genre: "article"
url: "https://epoch.ai/data-insights/agentic-inference-capacity-growth"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "記載値はEpoch AIのモデル推定。実際の性能はソフトウェア効率などで変わり、記事の不確実性区間は出荷数とハードウェア構成の不確実性を扱う一方、モデル化された推論性能の不確実性は含まない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124201178305364012"]
fetched_at: "2026-12-26T15:01:23.973561+00:00"
---

# Agentic inference capacity grew 4.6× in a year, versus 2.6× for compute capacity

## テーマ

- 長いキャッシュ済みコンテキストを持つagentic inferenceについて、AIチップ販売数とEpoch AIのInference Performance Index（IPI）を用い、チップ累積在庫の推定推論容量とピーク8-bit演算性能を四半期ごとに比較する。

## 著者の主張

- Epoch AIは、Q2 2025からQ2 2026にかけて、販売済みAIチップの累積agentic inference容量が4.6倍、ピーク8-bit computeが2.6倍になったと推定する。記事ではIPI v1の固定ワークロードとして、262,144 cached tokensと1,024 new tokensを使い、メモリ容量・帯域、チップ間通信、低精度演算などを考慮すると説明。GB300の推定容量はH100の約25倍で、8-bit FLOP/sは約2.5倍とする。容量推定は各カテゴリの累積販売数にチップごとのIPIスコアを掛けて合算し、Q2 2025値で正規化する。

## 裏取り・注意点

- 記事はモデル化したハードウェア性能を示すもので、実運用の性能測定ではない。Epoch AIのIPI解説は、この値を最適なハードウェア制約下での分析的推定とし、ソフトウェア成熟度の差をモデル化していないと説明する。同解説に記載された検証ではGB300上のKimi K3実測スループットは推定SOL性能の約50%に近く、5つの速度条件で平均絶対差は約12%だったが、これは今回の記事の全チップ・全ワークロードを独立検証した結果ではない。記事の90%不確実性区間は推論容量成長4.2–5.1倍、ピークcompute成長2.5–2.7倍で、出荷数とハードウェア構成の不確実性を対象とし、モデル化性能自体の不確実性は含まない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: [Epoch AIの分析記事](https://epoch.ai/data-insights/agentic-inference-capacity-growth)。方法とIPIの条件: [Inference Performance Index解説](https://epoch.ai/publications/inference-performance-index)。

## 変更履歴

- 2026-12-26: 初回登録
