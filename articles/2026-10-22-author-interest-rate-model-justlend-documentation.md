---
name: "Interest Rate Model — JustLend Documentation"
genre: "finance-quant"
url: "https://docs.justlend.org/developers/supply_and_borrow_market/interest_rate_model/"
published: "2026-10-22"
flags: ["unverified"]
risk_notes: "元投稿中のBTTステーキングAPR、JustLend各市場のAPY・利用率、担保係数、バリデータ集中度、損益分岐計算は、この文書では確認していない。金利モデルの説明は市場の現行レートや将来の収益を保証しない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/joejossy_12/status/2138074678526640394"]
fetched_at: "2026-12-31T12:07:52.209737+00:00"
---

# Interest Rate Model — JustLend Documentation

## テーマ

- JustLendの公式開発者向け文書。利用率に応じて借入金利・供給金利を算出するWhitePaperInterestRateModelとJumpRateModelV2のモデル式、パラメータを説明している。対象として記載されるネットワークはTRON Mainnet。

## 著者の主張

- 文書は利用率を borrows / (cash + borrows − reserves) と定義し、WhitePaper型の借入金利を a × u + b、供給金利を borrow_rate(u) × u × (1 − reserve_factor) と説明する。Jump型では利用率がkink未満か以上かで借入金利の傾きが変わる。これは文書に記載されたプロトコル仕様の説明であり、特定市場の現行レートや収益実績を示すものではない。

## 裏取り・注意点

- 公式文書本文でモデル名、式、パラメータの説明、文書末尾の日付を確認した。元投稿の具体的なAPR/APY、担保係数、集中度などの数値はこの資料の対象外で、ここでは裏付けていない。記載された式から将来の利回りや元本の安全性を推定することはできない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- JustLend公式開発者ドキュメント「Interest Rate Model」。

## 変更履歴

- 2026-12-31: 初回登録
