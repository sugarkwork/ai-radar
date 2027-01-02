---
name: "Codex PPT Skill"
genre: "coding-agent"
url: "https://github.com/ningzimu/codex-ppt-skill"
repo: "ningzimu/codex-ppt-skill"
license: "MIT"
stars: 8771
language: "Python"
created: "2026-04-26"
updated: "2026-11-16"
forks: 430
open_issues: 6
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 45362
archived: false
flags: ["unverified"]
risk_notes: "生成されるスライドはページ全体が画像の形式で、ページ要素を直接編集できない。READMEは、複数の生成経路や子agent対応による不安定さ・冗長さの可能性にも触れている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138961016587235609"]
fetched_at: "2027-01-02T07:29:53.427542+00:00"
---

# Codex PPT Skill

## 出来ること

- 記事、報告書、論文、講義ノート、Markdown、PDF、Wordなどをもとに、アウトラインと見た目を計画し、ページごとのスライド画像を生成してPPTXにまとめる。発表原稿を生成し、各ページのノートに入れる機能もREADMEに記載されている。

## 目的・背景

- 画像ベースのスライドを作るためのCodex向けskill。READMEによると、Codexのほか、SKILL.mdを扱えるClaude Code、OpenClaw、Hermes Agentでも利用できる。ページ要素は直接編集できない形式と説明されている。

## 依存関係

- 画像生成にはCodex内蔵機能、または設定した第三者APIなどを利用する。READMEは、非Codex環境では画像生成モデルや画像生成APIの設定が通常必要と説明している。

## 実行条件

- 対応agentにskillをインストールし、利用時にcodex-ppt skillを指定する。外部の画像生成APIを使う場合はAPI key、base URL、モデル名などの設定が必要になることがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対応agentにskillをインストールする。2. 入力資料と希望ページ数を指定してskillを実行する。3. 提示されたアウトライン、ページ要点、見た目、画像生成方法、サンプルページを確認する。4. 確認後に全ページを生成し、画像をPPTXに組み立てる。

## 変更履歴

- 2027-01-02: 初回登録
