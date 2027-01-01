---
name: "Anima Role Ref KV (Unofficial)"
genre: "image-gen"
url: "https://huggingface.co/clkara/Unofficial_Anima-Role-Ref-KV"
model: "clkara/Unofficial_Anima-Role-Ref-KV"
license: "other"
flags: ["unverified"]
risk_notes: "作者は元v3より画風とキャラクターのシルエットを保ちやすいと報告していますが、独立検証ではありません。配布ページは本モデルを元リポジトリのv3.0を基にした版と説明しています。"
downloads: 0
likes: 10
created: "2026-11-27"
updated: "2026-11-29"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/toyxyz3/status/2126342468295868475"]
fetched_at: "2027-01-01T19:24:14+00:00"
---

# Anima Role Ref KV (Unofficial)

## 出来ること

- 作者は、Anima Role Ref KVのv3を追加学習し、openpose風の形式によるポーズ参照に対応させたと説明しています。元のワークフローでも利用できるとのことです。

## 目的・背景

- 作者は、追加学習によって元v3より画風とキャラクターのシルエットを保ちやすくすることを狙ったと述べています。この効果は作者自身の観察として記載されており、独立した比較検証結果ではありません。

## 収録ファイル

- 作者によると、重みとサンプルワークフローを収録しています。カスタムノードは含まれず、元リポジトリから入手する必要があります。

## 実行条件

- ポーズ参照画像はSDPoseで生成したデータの形式に従う必要があると作者が説明しています。元リポジトリのカスタムノードが別途必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの説明では、元のワークフローで利用できます。結果が期待に沿わない場合、Anima Role Ref KV Applyのref_megapixelsまたはstrengthを調整するか、seedを変える方法が示されています。複雑なポーズの学習例は少ないとのことです。

## 変更履歴

- 2027-01-01: 初回登録
