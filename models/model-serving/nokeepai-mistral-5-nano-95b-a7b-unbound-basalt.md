---
name: "Mistral-5-Nano-95B-A7B-Unbound-Basalt"
genre: "model-serving"
url: "https://huggingface.co/nokeepai/Mistral-5-Nano-95B-A7B-Unbound-Basalt"
model: "nokeepai/Mistral-5-Nano-95B-A7B-Unbound-Basalt"
license: "other"
downloads: 0
likes: 12
created: "2026-12-20"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "元投稿の性能値にはモデルカード記載との差があります。モデルカードでは拒否率はlow/high/maxで0.0%/0.0%/1.56%（投稿は0.0%）、MMLU 86.33%、GPQA-Diamond 86.36%、HumanEval 94.51%（投稿のFlash値とは対象モデルも異なる）と記載されています。性能値は作者の報告であり、独立検証は未確認です。モデルカードは安全レイヤーを追加していないと述べ、利用者独自のモデレーションを勧めています。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135539793358663871"]
fetched_at: "2026-12-23T07:10:34Z"
---

# Mistral-5-Nano-95B-A7B-Unbound-Basalt

## 出来ること

- 作者のモデルカードでは、Mistral 5 Nano UnboundをNVIDIA Blackwell向けの単一Basaltファイルとして配布し、画像入力とMTP-3投機的デコーディングを備えると説明されています。作者はRTX PRO 6000とBasalt v0.10.0での測定として、単独268〜279 tok/s、バッチ時最大511 tok/s、53.1 GiB VRAM、ChartQA 9/10を報告しています。

## 目的・背景

- 作者は、ネイティブ重みからBasalt形式へ変換したUnbound版として説明しています。元投稿は速度を開発元測定値としています。掲載された性能値は作者の報告であり、独立した再測定結果ではありません。

## 収録ファイル

- モデルカードによると、重み・トークナイザー等を含む単一の `.basalt` ファイル（55.15 GiB、59.21 GB）です。作者は元チェックポイントとのビット単位の照合結果も記載しています。

## 実行条件

- モデルカード記載の条件はBasalt v0.10.0以降。推奨環境は32 GB級のNVIDIA Blackwell GPU（sm_120）と64 GB以上のシステムRAMです。16〜24 GBのBlackwellカードにも対応すると作者は記載していますが、RAMへのオフロード量が増えます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のモデルカード記載コマンド: `basalt serve Mistral-5-Nano-95B-A7B-Unbound-MXFP4.basalt --vision dynamic`。コンテキスト上限は最大1,048,576 tokensと記載され、既定値は32,768です。MTP-3は既定で有効、`--spec 0`で無効化できます。

## 変更履歴

- 2026-12-23: 初回登録
