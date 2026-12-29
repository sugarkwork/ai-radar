---
name: "Beyond Closed Vocabulary: Dynamic Open-Vocabulary Test-Time Adaptation"
genre: "article"
url: "https://arxiv.org/abs/2612.42588"
published: "2026-12-26"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138000064668688723"]
fetched_at: "2026-12-29T22:41:50.187811+00:00"
---

# Beyond Closed Vocabulary: Dynamic Open-Vocabulary Test-Time Adaptation

## テーマ

- 画像分類の対象語彙や画像分布が継続的に変化する環境での、視覚言語モデルのテスト時適応を扱う論文。著者は評価用ベンチマークと適応手法を提案している。

## 著者の主張

- 著者は、既知のクラスだけで適応すると未照会クラスの性能低下や語彙外入力への対応が課題になると説明する。提案手法SPARは、語彙外入力を判定するゲート、部分空間を保つ適応、固定容量の視覚メモリを組み合わせる。ImageNet-Cなどの評価で改善したと報告している。

## 裏取り・注意点

- arXivの要旨と、論文からリンクされた公式実装のREADMEで研究の概要を確認した。性能値は著者の実験報告であり、独立した実測ではない。READMEは論文を審査中と記載している。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文：https://arxiv.org/abs/2612.42588
著者が案内する公式実装：https://github.com/ahuteam/DOV-TTA

## 変更履歴

- 2026-12-29: 初回登録
