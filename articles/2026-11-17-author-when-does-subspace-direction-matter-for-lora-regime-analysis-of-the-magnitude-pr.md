---
name: "When Does Subspace Direction Matter for LoRA? Regime Analysis of the Magnitude Principle in Few-Shot Adaptation"
genre: "article"
url: "https://arxiv.org/abs/2611.23428"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2134890516651090052"]
fetched_at: "2026-12-21T06:27:46.464778+00:00"
---

# When Does Subspace Direction Matter for LoRA? Regime Analysis of the Magnitude Principle in Few-Shot Adaptation

## テーマ

- 少数のラベル付きデータでLoRAを学習する際、初期入力部分空間の方向が性能に影響する条件を分析する。

## 著者の主張

- 著者のNischal Subedi、Cencheng Shen、Peng Zhaoは、表現次元に比べてラベル付きデータが少なく、活性化部分空間がタスク構造に整合するときに初期方向が重要になると報告している。PivotLoRAは予測に関係する位置の活性化にPCAを適用して初期化し、学習初期に出力を保存する直交変換を一度行う。著者らによれば、BERT-baseの30条件中29条件で通常のLoRAを上回った。

## 裏取り・注意点

- 結果は著者による報告。独立した再現実験は未確認（unverified）。著者はラベル付きデータが増えると分類性能の改善幅が縮小すると述べている。整合係数による診断は分類を対象としており、自由生成への適用は確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2611.23428) 初回投稿2026年11月17日、改訂2026年12月18日。

## 変更履歴

- 2026-12-21: 初回登録
