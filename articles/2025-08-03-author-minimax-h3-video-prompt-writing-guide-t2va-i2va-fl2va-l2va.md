---
name: "MiniMax H3 Video Prompt Writing Guide (T2VA / I2VA / FL2VA / L2VA)"
genre: "prompt-design"
url: "https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md"
published: "2025-08-03"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2120503663714005097"]
fetched_at: "2026-12-03T06:19:06.841121+00:00"
---

# MiniMax H3 Video Prompt Writing Guide (T2VA / I2VA / FL2VA / L2VA)

## テーマ

- MiniMax H3で動画を生成するためのプロンプト作成ガイド。T2VA（テキストから映像・音声の時間軸を作成）、I2VA（画像の先頭フレームから展開）、FL2VA（先頭・末尾の画像間をつなぐ）、L2VA（末尾画像へ収束）を扱う。

## 著者の主張

- ガイドは、タスク別の指示文と共通フィールドの構成を示し、ショット、カメラ、動作、台詞、同期音声などを時間軸に沿って記述する方法を説明している。FL2VAでは先頭から末尾までの連続した変化を記述し、L2VAでは末尾画像に至るもっともらしい前段階からの経路を組み立てるよう案内する。これらは配布元ガイドの記述であり、生成品質の独立検証結果ではない。

## 裏取り・注意点

- 指定されたMiniMaxAI/MiniMax-H3リポジトリのガイド本文を確認した。文書は英語で書かれ、出力プロンプトの形式例も英語だが、これだけではモデルが利用者の入力・出力言語として対応する言語や日本語対応の範囲は確認できない。ガイドが述べる手順・構成と、生成結果への効果の実測は区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md
公開日の確認: https://huggingface.co/MiniMaxAI/MiniMax-H3/commits/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md

## 変更履歴

- 2026-12-04: 初回登録
