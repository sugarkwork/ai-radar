---
name: "Mixture of experts enables efficient, effective and interpretable protein representation"
genre: "article"
url: "https://www.nature.com/articles/s41592-026-03410-5"
published: "2026-12-15"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/peter_xie3/status/2135022883281801671"]
fetched_at: "2026-12-21T16:25:55.108377+00:00"
---

# Mixture of experts enables efficient, effective and interpretable protein representation

## テーマ

- ProteinMoE と呼ばれる疎な Mixture-of-Experts（MoE）型タンパク質言語モデルの設計と評価。

## 著者の主張

- 著者らは、ProteinMoE が 36 個の Transformer ブロックと各ブロック 8 個の expert を持ち、token ごとに top-two router で一部の expert を活性化すると説明している。論文では、UniRef90 と ColabFoldDB 由来の 1.2 兆アミノ酸で事前学習し、2,829 件の下流タスクで評価したと報告。著者らの比較では、同サイズの dense baseline に対する推論 FLOPs の削減や速度向上、各種タンパク質タスクでの性能を示している。これらは論文中の設計・評価と著者らの報告であり、ここで独立に再測定した結果ではない。

## 裏取り・注意点

- 一次資料である Nature Methods 論文本文を確認。論文は、expert 数が 8 個であることによる知識の混在・冗長性、デバイス間通信のオーバーヘッド、タンパク質配列データの不足を限界として挙げている。実行手順や環境構築のチュートリアルではなく、モデル設計・ベンチマークを説明する研究記事。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Nature Methods, “Mixture of experts enables efficient, effective and interpretable protein representation” — https://www.nature.com/articles/s41592-026-03410-5

## 変更履歴

- 2026-12-22: 初回登録
