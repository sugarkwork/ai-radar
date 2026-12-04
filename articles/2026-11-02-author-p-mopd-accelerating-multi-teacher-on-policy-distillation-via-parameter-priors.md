---
name: "P²-MOPD: Accelerating Multi-Teacher On-Policy Distillation via Parameter Priors"
genre: "article"
url: "https://arxiv.org/pdf/2611.03953"
published: "2026-11-02"
flags: ["unverified"]
risk_notes: "投稿文にあるStep-5 Previewの92層構成、Sparse GQA、100万トークン対応、508 TFLOPS、Opus比コスト、短板領域の32%から88%への改善は、この論文では確認できない。論文が報告する94.7%対80.9%は1.7Bモデルの平均回復率であり、投稿文のモデル・指標と同一とは確認できない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2120509429976379594"]
fetched_at: "2026-12-03T08:18:20.459761+00:00"
---

# P²-MOPD: Accelerating Multi-Teacher On-Policy Distillation via Parameter Priors

## テーマ

- 複数の専門モデルの能力を単一モデルへ統合する、マルチ教師オンポリシー蒸留（MOPD）の訓練を効率化する手法 P²-MOPD。

## 著者の主張

- 学生モデルと専門家モデルのパラメータ線形結合を微分可能なモデルとして扱い、混合係数と学生重みを同じ蒸留目的のもとで同時に最適化する。著者らは4領域・1.7Bおよび4B規模の実験で、同じ初期化のMOPDより速く均衡の取れた能力回復を報告し、1.7Bモデルの最終平均回復率を94.7%（MOPDは80.9%）としている。

## 裏取り・注意点

- 上記の性能値と比較は論文の著者による実験報告であり、ここでは独立に再現していない。論文の対象は蒸留手法の実験であり、投稿文にあるStep-5 Previewのモデル構成・長文脈性能・推論コスト・GPUカーネル性能を裏付ける資料ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文および書誌情報: https://arxiv.org/pdf/2611.03953 （書誌ページ: https://arxiv.org/abs/2611.03953）

## 変更履歴

- 2026-12-04: 初回登録
