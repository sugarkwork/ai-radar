---
name: "Speculative Self-Distillation enables Efficient Knowledge Internalization"
genre: "article"
url: "https://arxiv.org/abs/2611.12016"
published: "2026-11-09"
flags: ["unverified"]
risk_notes: "投稿文の「监督tokenを38–69%削減」は教師が生成するトークンの削減と誤解されうる。論文では各応答位置に損失を適用し、教師は系列生成時に全位置で評価される。削減対象はon-policy法との比較におけるsupervised tokens。評価は限られたタスク・モデル条件での著者報告であり、外部の強い別モデルを使う蒸留やAPI費用一般への効果は確認されていない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2127052606078156892"]
fetched_at: "2026-11-30T07:34:08.276148+00:00"
---

# Speculative Self-Distillation enables Efficient Knowledge Internalization

## テーマ

- Speculative Self-Distillation（SSD）による、文書中の知識を言語モデルに閉書籍で取り込む自己蒸留。論文の設定では、文書を見たモデルが教師、同じモデルの文書なし版が生徒となる。

## 著者の主張

- 各生成位置で教師・生徒の次トークン分布を比較し、発散が閾値を超えた位置では教師、それ以外では生徒がトークンを生成する。著者らはQwen3-4B-Instruct-2507による3つの知識獲得タスクで、on-policy自己蒸留に近い精度を38–69%少ないsupervised tokensで達成したと報告する。また、化学分野の忘却ストレステストではQwen2.5-7B-InstructでSSDの一般能力平均低下が1.4点、on-policy SDFTが4.5点だったとする。

## 裏取り・注意点

- 一次資料で確認した方式は、投稿文が示唆する「GPT-4o、o1、Claudeなど外部教師から中国モデルへ」の転移実験ではなく、同一モデルに文書を見せる自己蒸留である。supervised tokensは損失を適用した応答位置の数で、SSDでも全位置に損失が適用される。教師も全位置で評価されるため、38–69%は教師API呼び出し数や総計算量の削減率を示すものではない。評価値および実行時間は著者らの限定条件での報告で、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv、v1提出日2026-11-09、v2改訂日2026-11-24）: https://arxiv.org/abs/2611.12016
著者プロジェクトページ（手法・実験条件・数値）: https://ssd-distill.github.io/

## 変更履歴

- 2026-12-04: 初回登録
