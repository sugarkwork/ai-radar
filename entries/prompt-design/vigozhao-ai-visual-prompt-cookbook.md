---
name: "AI Visual Prompt Cookbook"
genre: "prompt-design"
url: "https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook"
repo: "VigoZhao/AI-Visual-Prompt-Cookbook"
license: "MIT"
stars: 990
language: "HTML"
created: "2026-05-11"
updated: "2026-12-15"
forks: 92
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 59
size_kb: 556230
archived: false
flags: []
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2132994113536495944"]
fetched_at: "2026-12-17T05:27:46.846684+00:00"
---

# AI Visual Prompt Cookbook

## 出来ること

- 画像生成用のスタイル指示をstyle.jsonとして整理したライブラリです。READMEではChatGPT、Claude、Nano Banana ProなどのLLM画像生成ワークフローで利用する方法を説明しています。

## 目的・背景

- READMEは、単発のテキストプロンプトを再利用・比較・反復しにくい課題に対し、視覚スタイルを構造化したstyle.jsonにまとめる目的を説明しています。出力の一貫性向上はREADMEに記載された説明です。

## 依存関係

- READMEから特定のソフトウェア依存関係は確認できません。利用には、長い構造化プロンプトを読み取って画像を生成できるLLM画像ワークフローが必要と説明されています。

## 実行条件

- READMEはstyle.jsonを読み取れるマルチモーダル画像モデルでの利用を想定しています。Midjourneyなどのテキスト専用ツールではJSONを使えないため、各スタイルのテキストプロンプトを使うよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Featured Styles、Quick Links、またはAll Stylesからスタイルを選ぶ。2. スタイルフォルダーのstyle.jsonを開いてコピーする。3. JSON全体をChatGPT、Claude、Nano Banana ProなどのLLM画像生成ワークフローに貼り付ける。4. environment_variablesの変数に値を入力するか、examples[*].valuesの例を編集する。5. 生成された画像プロンプトを画像モデルに渡す。

## 変更履歴

- 2026-12-17: 初回登録
