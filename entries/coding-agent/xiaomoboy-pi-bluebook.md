---
name: "Pi 学习蓝皮书｜Pi Coding Agent 中文学习路线"
genre: "coding-agent"
url: "https://github.com/xiaomoBoy/pi-bluebook"
repo: "xiaomoBoy/pi-bluebook"
license: "MIT"
stars: 359
language: "Markdown"
created: "2026-09-08"
updated: "2026-12-19"
forks: 24
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 28
size_kb: 11615
archived: false
flags: ["unverified"]
risk_notes: "unverified。README記載の学習内容・手順は掲載者の説明に基づくもので、実用性と再現性は未確認。Windowsの実画面とExtensionデスクトップ通知のシステム全体での確認は未完了とREADMEに記載。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135269253594964264"]
fetched_at: "2026-12-22T17:30:19.349259+00:00"
---

# Pi 学习蓝皮书｜Pi Coding Agent 中文学习路线

## 出来ること

- READMEでは、Pi Coding Agentを中国語で学ぶための手引きとして、インストール、認証、最初のタスク、Session、Context、Skill、Extension、Subagent、長期ワークフローを扱うと説明している。macOSとWindows Git Bashの案内があり、各課を「场景 → 概念 → 实操 → 验收」の流れで構成するとしている。

## 目的・背景

- READMEによると、対象は中国語話者の初心者。機能一覧から始めるのではなく、自分で結果を確認できる小さなタスクから学び、段階的に会話管理や拡張、長期ワークフローへ進む構成。プロジェクトはPi公式との提携・承認関係がないコミュニティ学習資料と明記されている。

## 依存関係

- README記載のサイト開発・プレビューにはGit、Node.js、npmが必要。`.nvmrc`はNode.js 22を指定すると説明している。繁体字版の同期にはPython 3と`requirements-dev.txt`の依存関係が必要。Piの利用そのものに必要な依存関係は、このREADME抜粋だけでは確定できない。

## 実行条件

- README記載のサイトプレビュー手順は、リポジトリをcloneして`cd pi-bluebook`、`npm ci`、`npm run docs:dev`を実行し、表示されたローカルURLを開く。停止はその端末で`Ctrl+C`。正式ビルド確認とプレビューには`npm run docs:check`、`npm run docs:preview`を案内している。これはウェブサイトの実行手順であり、Pi本体の実行条件とは別。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サイトをローカルで確認する場合、READMEの例に従い`git clone https://github.com/xiaomoBoy/pi-bluebook.git`、`cd pi-bluebook`、`npm ci`、`npm run docs:dev`の順に実行する。終端に表示されたローカルアドレスを開く。

## 変更履歴

- 2026-12-22: 初回登録
