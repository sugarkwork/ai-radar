---
name: "tufazip: Learning to Compress a Billion Bytes of Wikipedia"
genre: "article"
url: "https://tufalabs.ai/research/tufazip/"
published: "2026-10-14"
flags: ["unverified"]
risk_notes: "圧縮サイズ、ベンチマーク順位、比較結果は記事中の著者報告であり、独立した再現・検証は確認していない。実用時の再現性も未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/tufalabs/status/2123350647273631907"]
fetched_at: "2026-12-24T23:27:10.266811+00:00"
---

# tufazip: Learning to Compress a Billion Bytes of Wikipedia

## テーマ

- Transformerを予測器として使う損失なしテキスト圧縮。Wikipediaのenwik9（10億バイト）を対象に、モデルの事前学習済み重みを含む圧縮サイズを評価する。

## 著者の主張

- 著者は、記事公開時点でtufazipがLarge Text Compression Benchmarkの総合2位で、ニューラルネットワークを唯一の予測モデルとする項目では最良だったと報告している。最終構成は12層・1億6300万パラメータのTransformerで、enwik9を重みとデコーダ込み105,388,353バイトに圧縮したという。これらは記事中の著者報告である。

## 裏取り・注意点

- 記事は予測確率を算術符号化に使い、符号化・復号の双方で次トークン予測、トークンの符号化または復号、同一の学習更新を繰り返す手順を説明する。学習更新と確率計算の決定性が損失なし復元に必要と述べ、リプレイ窓、語彙数、パラメータ数の比較と計算量とのトレードオフも記載している。具体的な手順を含む作者本人の技術記事として採用。圧縮結果と順位は独立確認しておらず、再現性・実用性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Tufa Labsの著者本人による研究記事。公開日と手順・結果の記載は記事本文で確認。

## 変更履歴

- 2026-12-24: 初回登録
