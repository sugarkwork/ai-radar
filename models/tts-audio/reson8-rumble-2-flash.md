---
name: "Reson8/Rumble-2-Flash"
genre: "tts-audio"
url: "https://huggingface.co/Reson8/Rumble-2-Flash"
model: "Reson8/Rumble-2-Flash"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "精度や速度の数値は配布者が記載した評価結果で、独立実測ではありません。モデルカードに全45言語の一覧は見当たらず、公式ドキュメントの言語一覧はRumble-2 Flashの対応範囲と明示されていないため、対応言語の全範囲は未確認です。"
downloads: 4105
likes: 203
created: "2026-10-14"
updated: "2026-11-19"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/rezkhere/status/2123062314945655042"]
fetched_at: "2026-12-24T05:00:00Z"
---

# Reson8/Rumble-2-Flash

## 出来ること

- 音声を文字起こしする自動音声認識モデル。モデルカードでは45言語対応を掲げ、自動言語判定または言語の指定、数字を数字表記または単語表記にする設定、フィラーを残す設定、繰り返し語を保持する設定を説明しています。

## 目的・背景

- 配布者によると、Qwen3-ASRアーキテクチャを用いた約0.5Bパラメータのモデルで、TransformersとvLLMから利用できるようにしたとのことです。精度や速度の比較値は配布者による評価報告です。

## 収録ファイル

- モデル重み（Safetensors）、設定・トークナイザー関連ファイル、README.md、LICENSEを配布。

## 実行条件

- モデルカードはTransformers利用時の依存としてtorch、transformers、accelerateを記載し、vLLMでのサーブ例も掲載しています。重みはBF16、約0.5Bパラメータと表示。必要なGPUメモリや最低ハードウェア要件は確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語対応は確認できません。モデルカードは45 languagesと表示するものの全言語名を掲載しておらず、Reson8ドキュメントの日本語を含む一覧はRumble-2の項目に記載され、Rumble-2-Flashへの適用は明示されていません。（出典: https://huggingface.co/Reson8/Rumble-2-Flash）

## 使い方

- TransformersではAutoProcessorとAutoModelForMultimodalLMでモデルを読み込み、processor.apply_transcription_requestに音声と任意のlanguageを渡して入力を作成し、model.generateで推論します。languageを省略すると自動判定、指定するとその言語で認識する手順が記載されています。vLLMでの起動例とOpenAI互換形式のリクエスト例もあります。

## 変更履歴

- 2026-12-24: 初回登録
