---
name: "Introducing Sarvam Token Factory"
genre: "article"
url: "https://www.sarvam.ai/blogs/sarvam-token-factory"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "性能・コスト・本番利用に関する数値や効果はSarvamの報告で、記事中の測定条件は一部示されているが、独立検証はしていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tokufxug/status/2122512338448495003"]
fetched_at: "2026-12-22T12:18:59.622212+00:00"
---

# Introducing Sarvam Token Factory

## テーマ

- Sarvam Token Factoryの推論基盤について、推論エンジン、複数階層のキャッシュ、リクエストを振り分ける制御プレーンの構成と、モデル別の最適化事例を紹介する公式技術記事。

## 著者の主張

- Sarvamは、prefillとdecodeを別GPUプールに分け、GPUメモリと共有Mooncakeストアを使う多層キャッシュ、キャッシュ認識ルーティング、Admission制御などを実装したと説明する。DeepSeekのキャッシュヒット率やGLMのレイテンシ改善などの数値も掲載している。これらの性能・効果は記事著者の報告である。

## 裏取り・注意点

- 記事には構成要素や問題の切り分け、測定条件の一部が具体的に記載されている。たとえばGLM 5.3 Flashの比較では同じ2台のB200ノードとAgentXトレースを使ったとし、モデルのキャッシュ修正ではlookup/store位置をそろえた手法を説明している。これは記事を出典とする技術情報であり、独立した再現確認ではない。記事はToken Factoryの一般向けAPI利用手順を主題とせず、推論基盤の実装・運用事例を扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Sarvam AI公式記事「Introducing Sarvam Token Factory」。公開日: 2026-11-16。 https://www.sarvam.ai/blogs/sarvam-token-factory

## 変更履歴

- 2026-12-22: 初回登録
