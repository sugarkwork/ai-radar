---
name: "SnapRef v2s PRE1"
genre: "image-gen"
url: "https://huggingface.co/0ppxnhximxr/snapref-v2s"
model: "0ppxnhximxr/snapref-v2s"
license: "other"
downloads: 17757
likes: 81
created: "2026-11-23"
updated: "2026-12-05"
flags: ["unverified"]
risk_notes: "Styleモードはプレビュー、Mixモードは実験的で、Mixの組み合わせは学習・評価対象外と配布者が説明しています。重みはCircleStone Labs Non-Commercial License v1.2に基づく非商用利用限定です。記載された効果や評価値は配布者の報告で、独立検証は確認していません。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/toyxyz3/status/2125259256467542254"]
fetched_at: "2026-12-28T03:56:50Z"
---

# SnapRef v2s PRE1

## 出来ること

- 配布者の説明では、参照画像のキャラクターと見た目を別の場面に反映する「Character & Style」、キャラクターを参照してプロンプトで画風を指定する「Character」、参照画像の画風のみを取り込む「Style」が使えます。Styleは複数画像を指定可能。Mixでは画像ごとにモードを設定できますが、配布者は実験的機能としています。

## 目的・背景

- キャラクター参照向けSnapRef v2aを基に、画風のみを参照するStyleモードを加えたプレビュー版として公開されています。配布者は、Styleモード用の追加分岐を学習し、キャラクター情報を抑えて画風を扱う設計と説明しています。

## 収録ファイル

- 配布ページの一覧では、重み`snapref_v2s_pre1.safetensors`（約543 MB）、任意のFP8版、ComfyUIノード一式、10個のワークフロー、図版、チェックサム、LICENSE.md、NOTICE.txtを収録。

## 実行条件

- 配布者のQuick startでは、Anima base v1.0とそのtext encoder・VAE、ComfyUI、およびSnapRefノードが必要です。重みを`ComfyUI/models/loras/`に置き、ノードを`ComfyUI/custom_nodes/snapref/`へ配置して再起動します。汎用LoraLoaderまたは汎用Diffusers pipelineでの重み読み込みは非対応と明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページ記載の手順：1) Anima base v1.0とtext encoder、VAEを導入。2) リポジトリの`comfyui/snapref/`を`ComfyUI/custom_nodes/snapref/`へコピーしてComfyUIを再起動。3) 重みを`ComfyUI/models/loras/`へ配置。4) 用途に応じて配布ワークフローを開き、ノードで参照画像とモードを指定して生成します。Styleモードではキャラクターと場面をプロンプトに記述すると案内されています。

## 変更履歴

- 2026-12-28: 初回登録
