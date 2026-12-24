---
name: "In-gram: In-Context N-gram Memory for Hybrid Language Models with Fewer Attention Layers"
genre: "article"
url: "https://arxiv.org/abs/2612.39155"
published: "2026-11-11"
flags: ["unverified"]
risk_notes: "効果の報告はSWE-rebenchのエージェント軌跡を用いた16,384トークン文脈など、論文記載のモデル・データ・評価条件に基づく。別のモデルや用途での効果はこの資料からは確認できない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136148497824960764"]
fetched_at: "2026-12-24T18:17:54.661393+00:00"
---

# In-gram: In-Context N-gram Memory for Hybrid Language Models with Fewer Attention Layers

## テーマ

- ハイブリッド言語モデルに、直近のトークン列（N-gram）に対応する状態を保存・参照するIn-Context N-gram Memory（In-gram）を挿入し、コンテキスト内の反復を利用する設計。

## 著者の主張

- 著者らは、N-gramのハッシュでアドレスされるスロットへ後続トークンの情報を書き込み、同じN-gramが再出現した際に読み出す方式を提案。各トークン位置で6種類のcue長（1, 2, 4, 8, 16, 32）について読み書きを行い、モデル層に挿入して学習する。論文の実験では、SWE-rebenchのエージェント軌跡を使った設定で、In-gramを含むモデルの損失が比較対象より低かったと報告している。これらは著者らによる実験結果であり、一般の用途での性能を示すものではない。

## 裏取り・注意点

- 論文本文に、ハッシュによるスロットのアドレス付け、書き込み式、読み出しとゲートによる隠れ状態への加算、CPU上での書き込み・読み出しスケジュール計算、並列prefix scanを使う学習手順、デコード時の読み書きがコンテキスト長に依存しないという設計説明がある。評価はGPT-2 byte-pair語彙を用い、SWE-rebench軌跡を訓練・評価データとした研究内の条件。ここでは再実装や独立再現は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび同論文HTML本文。公開日、著者、要旨、方法、設定、実験条件を確認。

## 変更履歴

- 2026-12-24: 初回登録
