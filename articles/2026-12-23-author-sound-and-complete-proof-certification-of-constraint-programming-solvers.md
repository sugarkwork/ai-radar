---
name: "Sound and Complete Proof Certification of Constraint Programming Solvers"
genre: "article"
url: "https://arxiv.org/abs/2612.38733"
published: "2026-12-23"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136160908430741736"]
fetched_at: "2026-12-24T18:29:26.832182+00:00"
---

# Sound and Complete Proof Certification of Constraint Programming Solvers

## テーマ

- 制約プログラミング（CP）ソルバーが出す証明を検査するchecker「croc」の形式化と、soundnessおよびcompletenessの証明。

## 著者の主張

- 著者らは、FlatZincの形式意味論に対して証明系を定義し、checkerがsoundかつcompleteであることを証明したと説明している。手法の要点として、propagatorの推論条件をアルゴリズムから独立したconflict rulesとして定式化し、checkerを抽象証明系、整数変数とviews上の具体証明系、checker仕様、仕様を満たすと証明されたdecision layerの4層に分けている。また、fixpointで推論の取りこぼしがないことを調べるretention checkingを示し、Pumpkinのpropagator 4件の欠陥を検出したと報告している。これらの機能・結果は論文著者の記述であり、独立した実測として確認したものではない。

## 裏取り・注意点

- arXivの一次資料で論文の要旨と投稿日を確認。具体的な検査器の手法を説明する研究記事として登録する。checkerの実装・実行や、著者が報告する対応範囲および欠陥検出結果の再現はこの確認では行っていないため、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.38733

## 変更履歴

- 2026-12-24: 初回登録
