---
name: "STE80 Humanizer"
genre: "prompt-design"
url: "https://github.com/Dodaios/ste80-humanizer"
repo: "Dodaios/ste80-humanizer"
license: "MIT"
stars: 1400
language: "Python"
created: "2026-11-09"
updated: "2026-11-24"
forks: 98
open_issues: 2
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 14
size_kb: 722
archived: false
flags: ["unverified"]
risk_notes: "読みやすさや事実保持の効果はREADMEの説明に基づくもので、独立した実用・再現性の確認はない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/RoundtableSpace/status/2121592736872849587"]
fetched_at: "2026-12-15T10:43:34.393510+00:00"
---

# STE80 Humanizer

## 出来ること

- 公式READMEによると、Wikipediaの「Signs of AI writing」にある26の特徴を取り除く処理と、文をASD-STE100の「80%」相当に組み直す処理を組み合わせ、文章を読みやすく整える。既定のHumanize、Light、Strict STEのモードがある。READMEは、AI検出器を回避することを目的としていないと説明している。

## 目的・背景

- READMEは、長い文や複数の考えを含む文を簡潔にし、人が読みやすい文章にすることを目的として説明している。作者側の説明では、Pass 1でAI文体の特徴を除き、Pass 2で短い文・一文一項目・能動態などのSTE構造に整える。効果は独立実測ではなくREADME上の説明。

## 依存関係

- READMEに記載されたskills.sh経由の導入にはnpxを使う。利用には対応エージェントが必要で、READMEはClaude Code、Codex、Cursor、OpenCodeなどを挙げている。

## 実行条件

- READMEでは、インストール後に「/ste80-humanizer」を使う方法と、文章の人間らしさ調整・簡略化・STE化を依頼して自動起動させる方法を案内している。プロジェクト単位の導入が既定で、--globalを指定するとエージェント向けにグローバル導入できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：1. `npx skills add Dodaios/ste80-humanizer` を実行する。2. エージェントで `/ste80-humanizer` に続けて文章を入力するか、「Rewrite this README 80% of the way to ASD-STE100.」のように依頼する。Strict STEを使う場合は「strict」または「full STE」と依頼する。

## 変更履歴

- 2026-12-15: 初回登録
