---
name: "Inkling 2 Miniのループ型Transformerと公開モデルの紹介"
genre: "article"
url: "https://the-decoder.com/new-open-model-inkling-2-mini-thinks-in-loops-to-solve-problems-with-fewer-words-and-still-runs-on-a-laptop/"
published: "2026-11-21"
flags: ["unverified"]
risk_notes: "記事は「5.4B active per token」と記載するが、開発元の発表では「3.4B active」「5.4B weight activations per token」と区別されている。記事の32GB以上のMacで動作するという記述は今回確認した開発元の発表では確認できず、発表が示すのは約20GBのメモリフットプリントと48GB搭載Macでのデモ。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/aiznoh/status/2124433350198734976"]
fetched_at: "2026-12-27T00:12:06.426534+00:00"
---

# Inkling 2 Miniのループ型Transformerと公開モデルの紹介

## テーマ

- Thinking Machinesの公開モデル「Inkling 2 Mini」を紹介する記事。モデルのループ型Transformer構造、ベンチマーク結果、ローカル実行に関する説明を扱う。

## 著者の主張

- 記事によると、24層のうち中間12層を各トークンで3回実行することで、生成テキストを増やさず内部計算を増やし、少ないトークンで回答できるとしている。記事はテキストと画像を扱うこと、100万トークンのコンテキスト、Apache 2.0ライセンス、Macでのローカル実行なども記載している。これらは記事の記述であり、動作の独立検証を示すものではない。

## 裏取り・注意点

- 開発元の発表は、中間の12層を3回通す設計、総パラメータ26.4B、公開ウェイト、ベンチマーク値を説明している。パラメータについては、開発元は「3.4B active」と「5.4B weight activations per token」を別の値として記載しており、記事の「5.4B active per token」と食い違う。開発元はメモリフットプリントを約20GBとし、48GBメモリのMacBook Proでの実行例を掲載しているが、記事の「少なくとも32GBのMac」という条件は確認できなかった。性能やローカル実行条件は開発元自身の説明・評価を含み、独立実測とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://the-decoder.com/new-open-model-inkling-2-mini-thinks-in-loops-to-solve-problems-with-fewer-words-and-still-runs-on-a-laptop/
開発元の発表: https://thinkingmachines.ai/news/inkling-2-mini/

## 変更履歴

- 2026-12-27: 初回登録
