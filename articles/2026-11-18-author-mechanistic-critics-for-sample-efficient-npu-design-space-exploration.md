---
name: "Mechanistic Critics for Sample-Efficient NPU Design-Space Exploration"
genre: "article"
url: "https://arxiv.org/abs/2611.24733"
published: "2026-11-18"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123476405577040135"]
fetched_at: "2026-12-25T05:11:34.976831+00:00"
---

# Mechanistic Critics for Sample-Efficient NPU Design-Space Exploration

## テーマ

- LLM推論向けNPUの設計空間探索。CriticNPUは演算性能・HBM帯域・チップ間通信帯域の制約を使い、シミュレーション前に候補を選別する。実行後は演算子ごとの時間からprefillとdecodeを別々に分析し、次の構成変更を提案する。

## 著者の主張

- 著者らは6種類のLLMと各16の配備条件で評価し、prefillの74%、decodeの87.5%で比較対象中の最良または同率最良のレイテンシを得たと報告する。競合する探索手法に比べ、シミュレータ呼び出しは約半分だったという。

## 裏取り・注意点

- 論文第2～3節では、演算性能上限C、メモリ帯域B、演算強度Iから min(C, B×I) を求め、シミュレータ観測で演算子種類ごとの有効上限を校正する手順を説明している。評価はシミュレーションのみで、実チップでの性能は未確認。著者はMoEのルーティング偏りやコンパイラのスケジューリングなど、明示的にモデル化していない要因による精度低下も挙げている。数値は著者の報告であり、独立実測は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文概要 https://arxiv.org/abs/2611.24733 ／ 本文・付録 https://arxiv.org/html/2611.24733v1

## 変更履歴

- 2026-12-25: 初回登録
