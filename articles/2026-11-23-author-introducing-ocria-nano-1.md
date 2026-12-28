---
name: "Introducing OCRia-nano-1"
genre: "article"
url: "https://www.llamaindex.ai/blog/introducing-ocria-nano-1"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "426ms/ページ、ParseBench-2の59.2点、他方式との比較は記事内のLlamaIndexによる報告で、独立実測ではありません。投稿は複雑な表・レイアウトも処理可能と述べていますが、公式記事は日常文書や単純な表を推奨し、複雑な表はOCRia-1を推奨しています。実用性・再現性は未確認です。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2125161593608810758"]
fetched_at: "2026-12-28T01:20:04.933185+00:00"
---

# Introducing OCRia-nano-1

## テーマ

- LlamaIndex公式ブログによる、CPU向け文書解析パイプラインOCRia-nano-1の紹介。LiteParseを通じて利用するモデルの構成、性能、利用手順を説明している。

## 著者の主張

- 著者は、OCRia-nano-1を8.1Mパラメータの軽量モデル群として紹介し、単一コアで平均426ms/ページ、16ワーカーで27.8ページ/秒、ParseBench-2で総合59.2・表59.5と報告している。Markdown、JSON、プレーンテキストの出力に対応し、JSONではテキストとバウンディングボックスを扱えるとしている。CJK、右から左に書く文字体系などの認識も説明している。記事の例では `pip install liteparse`、`lit models pull ocria-nano`、`lit parse doc.pdf --format markdown` の順に実行する。著者は日常文書や単純な表を含む請求書などを用途に挙げ、複雑な表、手書き、劣化の激しいスキャン、数式を含む文書にはOCRia-1を推奨している。

## 裏取り・注意点

- 公式ブログ本文で公開日と利用コマンド、出力形式、対応スクリプトの記述を確認。性能値や比較結果は記事著者の報告として扱い、独立した実測とは区別した。投稿の複雑な表対応という表現は、公式記事がOCRia-1を推奨する文書範囲と異なるため、公式記事の案内に合わせて記載した。記事はOCRia-nano-1の重みをmodified Open RAIL-M、LiteParseをApache 2.0と別々に説明している。

対応言語: OCR認識はLatin、Chinese/Japanese/Korean (CJK)、右から左に書く文字体系、その他のスクリプトに対応すると記事が説明。（出典: https://www.llamaindex.ai/blog/introducing-ocria-nano-1）
日本語対応: OCR入力の日本語はCJK対応として記事に明記。個別の精度条件や日本語出力機能の説明は記事にない。（出典: https://www.llamaindex.ai/blog/introducing-ocria-nano-1）

## 出典

- LlamaIndex公式記事「Introducing OCRia-nano-1」 https://www.llamaindex.ai/blog/introducing-ocria-nano-1

## 変更履歴

- 2026-12-28: 初回登録
