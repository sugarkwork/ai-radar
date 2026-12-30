---
name: "Scaling General Architectures and Optimizers with Automatic Parameterization"
genre: "article"
url: "https://arxiv.org/abs/2612.46437"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "著者らは複数のモデル群・オプティマイザで学習率の転移を実験したと報告しているが、独立した再現確認はしていない。論文自身が、学習トークン数に応じた規則は導かないこと、有限サイズ効果や一部の未対応命令などの限界を挙げている。利用時は対象プログラムと条件を確認すること。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138330672171249715"]
fetched_at: "2026-12-30T21:50:57.832017+00:00"
---

# Scaling General Architectures and Optimizers with Automatic Parameterization

## テーマ

- ニューラルネットワークの幅・深さ・コンテキスト長・バッチサイズを拡大するとき、初期化や学習率などをどう変えるかを、学習プログラムの命令と値のスケーリングから導く automatic parameterization（AutoP）の提案。

## 著者の主張

- 著者らは、非線形命令への入力を構成する各項が極限で無視されない「maximal balance」をスケーリング規則の共通原理として提示し、AutoPが既存のμP、深さ方向の規則、バッチサイズのSDE規則を再現すると主張している。論文では、35のHugging Face Transformers Flaxモデルファミリーと17のオプティマイザを対象に規則を導出し、訓練した範囲で学習率が幅をまたいで転移したと報告する。これらは論文の著者による報告であり、独立実測ではない。

## 裏取り・注意点

- 論文付録AにはJAXで書いた3層MLPとAdamの例があり、program_at関数、autopによる幅スケーリング規則の導出、rule.applyによる適用、checkによる別の指数設定の検査を示す。これは記事自体に掲載された手順・コード例であり、ここでは実行・再現確認していない。論文の付録Fは、学習トークン数に応じた規則を決めないこと、有限サイズ効果、データ統計に関する仮定、ガウス乱数の仮定、未対応命令の例などを限界として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXivの論文本文・付録（v1）。公開日、著者、概要、コード参照および具体的な使用例を確認。

## 変更履歴

- 2026-12-30: 初回登録
