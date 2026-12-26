---
name: "AI Video Production Editor"
genre: "video-gen"
url: "https://github.com/LudwigKienle/ai-video-production-editor"
repo: "LudwigKienle/ai-video-production-editor"
language: "TypeScript"
updated: "2026-12-23"
commit_cadence: "daily"
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるローカルモデルのワークフローは、確認できたREADME本文では詳細を確認できません。READMEは「local-first」と説明していますが、ローカルでの生成機能や対応モデルまでは確認できません。"
stars: 230
forks: 52
open_issues: 7
size_kb: 82708
created: "2026-05-03"
license: "GPL-3.0"
commits_30d: 70
commits_90d: 100
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2123997834420658568"]
fetched_at: "2026-12-26T08:27:37.093062+00:00"
---

# AI Video Production Editor

## 出来ること

- READMEでは、脚本から監督パス、ストーリーボード、撮影、レビュー、編集、カラー、書き出しまでを一つのプロジェクトで扱う制作アプリと説明されています。脚本から登場人物・場所・小道具を抽出し、ショットリスト作成、生成モデルの選択、連続性レビュー、撮り直しキュー、タイムライン編集に進む流れが記載されています。3Dプレビズでは参照画像からブロックアウトを作成し、カメラ移動をキーフレーム設定して映像生成用のモーション参照にする機能も紹介されています。これらはREADMEに記載された機能説明で、独立した動作確認ではありません。

## 目的・背景

- 作者は、脚本・ショット・生成素材・編集・書き出しをローカルのプロジェクトフォルダーにまとめ、ショットごとにモデルを選べる制作ワークステーションとして説明しています。READMEにはクラウドAPI用の利用者自身のキーを使う旨があります。

## 依存関係

- READMEはElectronとReactを使ったデスクトップアプリと説明し、fal.ai、Replicate、Gemini、xAI、ElevenLabs、RunwayのAPIキー持ち込みを案内しています。個別機能の依存関係やローカルモデル実行時の要件は、確認できたREADME本文からは特定できません。

## 実行条件

- READMEにはmacOS向けDMGとWindows向けEXEの配布案内があります。クラウドAPIの利用には各サービスのキーが必要とされています。ローカル生成に必要なハードウェアや、OS別の詳細要件は確認できた本文に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、プロジェクト形式を選び、脚本を作成または生成してAnalyze Scriptで登場人物・場所・小道具を抽出し、Director passでショットリストを作成、Conceptで人物と環境を設定、StoryboardとFilmingでフレームやクリップを生成し、連続性レビューと撮り直しキューを経て編集・カラー・音声・書き出しを行う、というものです。

## 変更履歴

- 2026-12-26: 初回登録
