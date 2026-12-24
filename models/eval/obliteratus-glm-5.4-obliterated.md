---
name: "GLM-5.4-OBLITERATED"
genre: "eval"
url: "https://huggingface.co/OBLITERATUS/GLM-5.4-OBLITERATED"
model: "OBLITERATUS/GLM-5.4-OBLITERATED"
license: "other"
flags: ["unverified"]
risk_notes: "LYSIOSが報告したベンチマーク値、拒否率、必要GPU構成はモデルカード本文で確認できず、独立検証も未確認。ライセンスの具体的条件も不明。"
downloads: 0
likes: 12
created: "2026-12-24"
updated: "2026-12-24"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/SlipperyGem/status/2136138565117480965"]
fetched_at: "2026-12-24T23:23:02.677263+00:00"
---

# GLM-5.4-OBLITERATED

## 出来ること

- GLM-5.4を元にしたテキスト生成モデルとしてHugging Faceに掲載されている。LYSIOSは、拒否率を約1%に下げ、複数の能力・サイバー系ベンチマークで元モデルと同等以上だったと報告している。数値は投稿者の主張で、独立検証済みではない。

## 目的・背景

- LYSIOSの投稿は、GLM-5.4の拒否動作を抑えた派生モデルとして紹介している。変更方法や評価条件の詳細は、取得できた一次資料から確認できなかった。

## 収録ファイル

- 投稿者はネイティブMXFP8、727 GBと説明している。リポジトリ内のファイル一覧は確認できていない。

## 実行条件

- 投稿者はvLLMの `vllm/vllm-openai:glm54` を使い、4×GB300、8×B200、または8×H200で動作すると報告している。実行条件は独立確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデル配布ページを参照。具体的なロード手順は確認できていない。

## 変更履歴

- 2026-12-24: 初回登録
