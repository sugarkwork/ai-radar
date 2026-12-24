---
name: "Total-Recall-8B-GGUF"
genre: "rag"
url: "https://huggingface.co/mradermacher/Total-Recall-8B-GGUF"
model: "mradermacher/Total-Recall-8B-GGUF"
license: "other"
downloads: 0
likes: 1
created: "2026-12-23"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "配布ページ本文およびREADMEを取得できず、日本語対応、64バイトの候補絞り込み方式、563GBから2.25GBへの削減、BEIRでの精度維持は一次資料で未確認。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/rS_alonewolf/status/2135933488650187188"]
fetched_at: "2026-12-24T04:27:29.288250+00:00"
---

# Total-Recall-8B-GGUF

## 出来ること

- Hugging Faceのモデル一覧では、Total-Recall-8B-GGUFが8Bモデルとして掲載されている。投稿者は、この埋め込みモデルを使った文書検索について、日本語対応とメモリ使用量削減を説明しているが、配布ページ本文を確認できず、機能や効果は未検証。

## 目的・背景

- 投稿者の説明によると、数千万件の文書を検索する際のメモリ使用量を抑える目的で、文書ごとの小さな情報で候補を絞り、残った候補の詳細データをSSDから読み込む方式を使う。3,520万件でのメモリ削減とBEIR評価の結果も投稿に記載されているが、一次資料では確認できていない。

## 収録ファイル

- GGUF形式のモデル配布としてHugging Faceのモデル一覧に掲載。具体的な量子化ファイルとサイズは配布ページ本文を取得できず確認できていない。

## 実行条件

- モデルの実行環境、依存関係、対応ランタイムは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのREADMEを取得できず、具体的なロード手順は確認できていない。

## 変更履歴

- 2026-12-24: 初回登録
