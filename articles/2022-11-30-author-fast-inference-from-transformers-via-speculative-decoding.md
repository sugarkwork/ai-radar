---
name: "Fast Inference from Transformers via Speculative Decoding"
genre: "article"
url: "https://arxiv.org/abs/2211.17192"
published: "2022-11-30"
flags: ["unverified"]
risk_notes: "論文記載の実験結果は著者らの報告であり、ここでは独立に再現・実測していない。実験条件はT5-XXL（11B）とT5-small（77M）など、バッチサイズ1・単一TPU-v4での評価であり、他のモデルや環境で同じ速度向上が得られるかは未確認。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/GonnabeNikhil/status/2132083480960118906"]
fetched_at: "2026-12-14T07:39:24.150342+00:00"
---

# Fast Inference from Transformers via Speculative Decoding

## テーマ

- 自己回帰型Transformerのデコードを、近似モデルの予測と対象モデルによる並列検証で高速化する推測デコード。

## 著者の主張

- 論文は、近似モデルで複数トークンを提案し、対象モデルで候補を並列評価して受理・棄却し、棄却時は調整した分布から補正トークンをサンプリングする手順を示す。適切な補正により対象モデル単独の場合と出力分布を保ちながら、逐次的な対象モデル呼び出しを減らせると説明している。著者らはT5-XXLで標準T5X実装に対する2～3倍の高速化を報告している。

## 裏取り・注意点

- arXiv掲載の論文本文にアルゴリズムと実験設定を確認。速度向上は近似モデルの受理率、近似モデルの実行コスト、並列計算資源などに依存し、追加の並列評価により総演算量が増える場合がある。報告された速度は著者らのT5実験結果であり、別環境での効果は未確認。投稿者の「小さなオープンウェイトモデルから推論システムを自作する」という学習手順は投稿者の提案であり、この論文がその全工程を指示・実証しているわけではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文「2 Speculative Decoding」「3 Analysis」「4 Experiments」およびarXiv掲載情報。Yaniv Leviathan、Matan Kalman、Yossi Matias、arXiv:2211.17192。初版公開日 2022-11-30。

## 変更履歴

- 2026-12-14: 初回登録
