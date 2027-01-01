---
name: "MrBeast.skill"
genre: "coding-agent"
url: "https://github.com/alchaincyf/mrbeast-skill"
repo: "alchaincyf/mrbeast-skill"
license: "MIT"
stars: 136
language: "Python"
created: "2026-04-06"
updated: "2026-10-13"
forks: 37
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 168
archived: false
flags: ["unverified"]
risk_notes: "READMEは「漏洩した36ページの社内研修資料」などを調査素材として挙げていますが、各主張・数値・由来の独立した検証はこの資料だけでは確認できません。応答例や推奨指標はリポジトリ掲載内容として扱い、効果の実証とは区別してください。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138591309636284512"]
fetched_at: "2027-01-01T12:21:09.820403+00:00"
---

# MrBeast.skill

## 出来ること

- MrBeastの動画制作手法を題材にした Agent Skill。READMEでは、タイトル・サムネイル・冒頭のHook・動画のテンポに関する手法と、CTR・平均視聴時間などの考え方を扱うと説明されています。4つのスクリプトとして、YouTube字幕取得、タイトルパターン分析、台本のリテンション確認、サムネイルとタイトルの相互補完性チェックが記載されています。

## 目的・背景

- READMEによると、内部研修資料、ポッドキャスト、決策記録、外部批評などを調査し、6つの心智モデルと8つの意思決定ヒューリスティックをまとめた内容です。情報源や各手法の有効性はREADMEの記述であり、この資料だけでは独立検証されていません。

## 依存関係

- README記載のインストール方法は `npx skills add alchaincyf/mrbeast-skill` またはGit cloneです。字幕取得スクリプトや分析スクリプト個別の依存関係は、添付READMEには記載されていません。

## 実行条件

- READMEは Agent Skills 対応ランタイムでの利用を案内し、Claude Code、Codex、Cursor、OpenClaw、Hermes Agent、CodeBuddy、Workbuddy、Gemini CLI、OpenCodeなどを例示しています。実際のランタイム別互換性や各スクリプトの実行条件は、このREADMEだけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンド `npx skills add alchaincyf/mrbeast-skill` でインストールし、エージェントに動画タイトルの改善やリテンション曲線の確認などを依頼します。コマンドは実行していません。

## 変更履歴

- 2027-01-01: 初回登録
