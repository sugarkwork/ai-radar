---
name: "Looped Transformers: Thinking twice with the same weights"
genre: "article"
url: "https://huggingface.co/spaces/dlouapre/looped-transformers"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "記事中の小規模実験は著者の報告で、独立した再現確認はしていない。著者自身も、約100万パラメータのモデルによる単一の合成タスクであり、大規模言語モデルでの性能測定ではないと説明している。大規模モデルに関する数値や効果も、記事が各社発表として紹介している内容と著者の実験結果を区別して読む必要がある。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/NFT_Chen/status/2125618760673591576"]
fetched_at: "2026-12-29T00:39:28.944794+00:00"
---

# Looped Transformers: Thinking twice with the same weights

## テーマ

- 同じTransformer層を繰り返し適用するループ型アーキテクチャについて、仕組み、計算とパラメータ数のトレードオフ、小規模な合成実験を解説する。

## 著者の主張

- 記事は、ループにより保存する重みを増やさず逐次計算を増やせる一方、計算コストやKVキャッシュ等の制約があると説明する。著者の小規模実験では、反復が推論ホップの処理に役立つ例や、ゲートなしで内部状態が増大する例を報告している。これらは著者の説明・実験報告であり、大規模モデル一般の独立検証結果ではない。

## 裏取り・注意点

- 記事本文には、ループの構成（prelude/core/coda）、層の反復、ゲートによる状態更新の説明と、小規模実験の設定・観察が記載されている。本文末尾には実験再現に関する節と出典一覧がある。著者は小規模モデルが約100万パラメータで単一の合成タスクを扱い、言語モデルとは注意機構や入力形式も異なるため、大規模モデルの測定値として解釈しないよう明記している。実用上の性能や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- David Louapre, “Looped Transformers: Thinking twice with the same weights,” Hugging Face Spaces. 記事本文にはInkling 2 MiniおよびGLM-5.4の各社資料への参照と、著者の小規模実験・再現資料への案内がある。

## 変更履歴

- 2026-12-29: 初回登録
