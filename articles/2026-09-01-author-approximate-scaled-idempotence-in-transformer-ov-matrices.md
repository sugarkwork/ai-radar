---
name: "Approximate Scaled Idempotence in Transformer OV Matrices"
genre: "article"
url: "https://arxiv.org/abs/2609.01129"
published: "2026-09-01"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136144378569662673"]
fetched_at: "2026-12-24T18:15:33.937853+00:00"
---

# Approximate Scaled Idempotence in Transformer OV Matrices

## テーマ

- Transformerのattention headにおけるoutput–value map Tについて、T²がTのスカラー倍に近づく「approximate scaled idempotence」を調査した研究論文。

## 著者の主張

- 著者らは7個のcheckpointで4,526 headを調べ、262 headについてT²とTの squared Frobenius cosine が0.9以上だったと報告。4つの言語モデルで選択したheadを編集すると、WikiText-2上の次トークン分布の平均KL divergenceは、対応するランダム編集の1.18〜2.21倍になったという。Qwen3の2モデルでは、選択headの低ランク近似にvalue weightsを再利用すると改善したが、再構成誤差の低さでheadを選ぶ場合は効果が小さかったと述べる。著者ら自身、これらの結果は感度の高い方向を示すもので、厳密なscaled idempotenceが機能上望ましいことを立証しないとしている。

## 裏取り・注意点

- arXiv掲載の論文要旨と書誌情報を確認。数値・実験結果は論文著者の報告であり、独立した再現確認ではない。arXivページにはコードと結果の補足ファイルへのリンクも掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2609.01129

## 変更履歴

- 2026-12-24: 初回登録
