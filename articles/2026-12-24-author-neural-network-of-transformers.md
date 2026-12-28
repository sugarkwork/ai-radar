---
name: "Neural Network of Transformers"
genre: "article"
url: "https://www.alphaxiv.org/abs/2612.nnt"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "記載された性能値は著者らの論文内実験の報告で、独立再現を確認したものではない。sorting・加算・反転の結果はテストしたモデルと入力長に限られ、全般的な優位性を示すものではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137127851543683081"]
fetched_at: "2026-12-28T07:17:42.646301+00:00"
---

# Neural Network of Transformers

## テーマ

- 複数のセル状態を持ち、セル間で学習された線形写像によるメッセージを交換するTransformer構成「Neural Network of Transformers（NNT）」と、ループ型Transformer等との長さ汎化実験を扱う論文記事。

## 著者の主張

- 著者らは、8×8の64セルがTransformerブロックを共有する構成について、学習時より長い入力を使うsorting、二進加算、リスト反転の実験で、比較したループ型モデルより高いbit accuracyを示し、sorting構成ではパラメータ数が比較対象の4分の1未満だったと報告している。また、言語モデリングでは、双方に学習済みの層間skip connectionがある条件で12層Transformerより低いvalidation lossを報告している。

## 裏取り・注意点

- 記事本文は構造、学習・評価設定、比較対象、実験値と対照実験を記載する論文の解説。主な長さ汎化実験では学習長4〜16、sortingの評価長50、加算と反転の評価長20。反転ではbit accuracyが高くても系列全体の正解率が低い例が示され、全タスクで一様な改善ではない。言語モデリングの改善はskip connectionを双方が持つ条件に限られ、処理速度は比較Transformerより低かったと記載されている。性能値は著者らの実験報告で、独立検証は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- alphaXiv掲載の論文記事「Neural Network of Transformers」。著者 Abderrahmene Hamdi、Ryohei Sasano。https://www.alphaxiv.org/abs/2612.nnt

## 変更履歴

- 2026-12-28: 初回登録
