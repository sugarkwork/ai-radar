---
name: "Text2Villa: Hierarchical Generation of 3D Indoor Environments with Physics-Aware Analysis-by-Synthesis"
genre: "article"
url: "https://arxiv.org/abs/2607.17145"
published: "2026-07-19"
flags: ["unverified"]
risk_notes: "unverified。論文に記載された手法・結果の記述を確認したが、実用性や再現性は独立に確認していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130693962776388049"]
fetched_at: "2026-12-28T09:49:27.777417+00:00"
---

# Text2Villa: Hierarchical Generation of 3D Indoor Environments with Physics-Aware Analysis-by-Synthesis

## テーマ

- 自然言語から複数階・多角形境界を持つ3D屋内環境を生成し、家具などの配置を物理・意味制約に沿って調整する手法を扱う研究論文。

## 著者の主張

- 著者らは、複数階の建築レイアウト生成と、物体の支持面・収納空間などの関係を表すAffordance-driven Physical-Semantic Scene Graph（A-PSSG）に基づく配置を組み合わせる手法を提案している。配置段階では幾何衝突検出とマルチモーダルLLMによる意味評価を用い、観察・評価・修正を反復すると説明している。性能や物理的妥当性に関する記述は著者らの論文中の報告。

## 裏取り・注意点

- 論文本文が手法の一次資料であり、論文に記された工程を確認した。著者らは多階データセットでレイアウト生成器を微調整し、A-PSSGに基づく制約付き反復最適化でメッシュ衝突、浮遊、収納空間への配置失敗などを扱うと説明している。独立した実装検証や再現性評価は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文](https://arxiv.org/abs/2607.17145)

## 変更履歴

- 2026-12-28: 初回登録
