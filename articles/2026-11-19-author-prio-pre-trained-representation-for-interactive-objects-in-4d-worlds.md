---
name: "PRIO: Pre-trained Representation for Interactive Objects in 4D Worlds"
genre: "article"
url: "https://arxiv.org/html/2611.25500v1"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2124405020380803387"]
fetched_at: "2026-12-26T21:24:08.921109+00:00"
---

# PRIO: Pre-trained Representation for Interactive Objects in 4D Worlds

## テーマ

- 静的なメッシュ、点群、または3D Gaussianから、物理的な操作に応じた変形を生成するPRIOの表現とシミュレーション手法。

## 著者の主張

- 著者らは、PRIOが静的形状から物体ごとの線形なconfiguration spaceを一度のネットワーク推論で予測し、その後はLagrangian dynamicsで外力や操作に応じた変形を計算すると説明している。時間ステップ中にネットワークを再実行せず、必要な量を事前計算して再利用できるという。論文の例では、145K三角形の枕が単一GPUで1ステップ7.6 ms、合計約100万三角形のぬいぐるみ8体が平均25 ms/stepと報告されている。これらは著者の実験設定での報告値。

## 裏取り・注意点

- 論文本文で、入力形状から変形空間を予測する定式化、外力を一般化座標へ写像してimplicit Eulerで積分する手順、ネットワーク推論後に時間ステップで再推論しない構成を確認。メッシュ・点群・3D Gaussianの例も掲載されている。unverified：本記事の記述は論文の説明と著者報告に基づき、独立した実装確認・再現性確認はしていない。論文が示す性能値は記載されたシミュレーション例に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [PRIO: Pre-trained Representation for Interactive Objects in 4D Worlds](https://arxiv.org/html/2611.25500v1)

## 変更履歴

- 2026-12-26: 初回登録
