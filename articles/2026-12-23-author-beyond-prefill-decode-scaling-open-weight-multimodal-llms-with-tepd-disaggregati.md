---
name: "Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation"
genre: "model-serving"
url: "https://blog.cloudflare.com/tepd-disaggregation/"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "効果・数値はCloudflareが記事内で報告した結果で、独立実測ではない。DeepSeek-V4.1-Flash-1214を使ったCloudflareの本番構成と評価条件に基づくため、他のモデルや環境で同様の改善が得られるかは未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/KOF97AI/status/2137812664810455308"]
fetched_at: "2027-01-01T01:18:21.412957+00:00"
---

# Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation

## テーマ

- Cloudflare Workers AIのマルチモーダル推論基盤で、従来のprefill-decode分離にトークナイズと画像エンコードの分離を加えたTEPD（tokenize-encode-prefill-decode）構成を解説する。各段階を独立したサービスプールとして拡張し、MooncakeによるKVキャッシュ共有とキャッシュを考慮したルーティングを組み合わせる設計が中心。

## 著者の主張

- 著者らは、DeepSeek-V4.1-Flash-1214の本番トラフィックで、切り替え前後にp95 TTFTが10.31秒から4.96秒へ51.9%低下し、毎秒の処理prompt token数が24.2%増えたと報告する。また、キャッシュ済みprefixを持つマルチモーダル要求でエンコードの92.36%を省けたとしている。記事の制御評価では、指定された構成と負荷のもとでPD構成との比較も示す。

## 裏取り・注意点

- 公式記事には構成と評価条件が記載されている。例としてエンコーダー分離の比較では、各構成に4基H200のprefill podと8基H200のdecode podを置き、TEPD側に1基H200のencoder replicaを4つ、CPU-only tokenizer replicaを4つ配置。MP-DocVQAの512問を並列度4・16・32で各3回再生したと説明する。本番値や性能改善はCloudflareによる報告であり、独立測定ではない。結果は同社のモデル、クラスタ、トラフィックおよび評価条件に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式エンジニアリングブログ。著者：Kaushik Chatterjee、Kevin Flansburg。公開日：2026-12-23。

## 変更履歴

- 2027-01-01: 初回登録
