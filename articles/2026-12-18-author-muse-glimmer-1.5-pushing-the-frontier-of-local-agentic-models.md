---
name: "Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models"
genre: "article"
url: "https://research.meta.ai/blog/muse-glimmer-1-5"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-19"
first_seen: "2026-12-19"
risk_notes: ""
sources: ["https://x.com/AIatMeta/status/2134035004175028414"]
fetched_at: "2026-12-19T02:15:45.422708+00:00"
---

# Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models

## テーマ

- Meta ResearchによるMuse Glimmer 1.5と、ローカル推論パッケージmuse-inferenceの紹介。モデル概要、量子化、ローカル実行手順、評価結果を扱う。

## 著者の主張

- MetaはMuse Glimmer 1.5を30Bの密なマルチモーダル言語モデルと説明し、画像・動画入力、エージェントおよびコーディング性能、ローカル実行を特徴として挙げている。INT4とNVFP4の量子化版、複数の実行環境への対応、Apache 2.0での提供も述べている。ベンチマーク値や速度はMetaの記事内の報告である。

## 裏取り・注意点

- 記事掲載の手順は `uv venv --python 3.12 .venv`、仮想環境の有効化、`uv pip install muse-inference`、`muse-inference pull glimmer_1_5`、`muse-inference serve`。記事はローカルHTTPサーバーが起動すると説明している。量子化版の目安として4-bit重みと1M KV cacheに約22 GiB、別途ランタイム計算・活性バッファに約2.5–3.5 GiBが必要と記載している。記事記載の手順・性能・要件は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Meta Research, “Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models.” 記事に公開日、ローカル実行手順、モデル・量子化の説明、Metaによる評価結果を掲載。

## 変更履歴

- 2026-12-19: 初回登録
