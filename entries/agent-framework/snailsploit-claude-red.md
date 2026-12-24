---
name: "claude-red"
genre: "agent-framework"
url: "https://github.com/SnailSploit/Claude-Red"
repo: "SnailSploit/Claude-Red"
license: "MIT"
stars: 13534
language: "Python"
created: "2026-03-04"
updated: "2026-11-17"
forks: 1964
open_issues: 53
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 1614
archived: false
flags: ["unverified"]
risk_notes: "READMEはEDR回避、データ窃取、永続化などを含む攻撃手法を案内すると説明している。許可を得た評価環境での利用を前提とする。実用性や各スキルの内容は独立検証していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2136115033125892538"]
fetched_at: "2026-12-24T21:43:25.053624+00:00"
---

# claude-red

## 出来ること

- Claude Skills向けのSKILL.md形式のセキュリティ手法集。READMEのスキル一覧ではWeb脆弱性、無線、クラウド、モバイル、ファジング、AIセキュリティなどを扱うと説明されている。

## 目的・背景

- READMEは、許可済みのレッドチーム評価、バグバウンティのトリアージ、セキュリティ研究、CTF準備、訓練、攻撃面の調査を用途として挙げている。

## 依存関係

- READMEに記載された推奨導入方法はGitでリポジトリを取得し、Claude環境のスキルディレクトリへ配置する方法。個別スキルや用途ごとの追加依存関係はREADME本文から確認できない。

## 実行条件

- READMEはClaude Skills system、Claude Code、Claude.aiでの利用方法を記載。Claude.aiではSKILL.mdの内容をProjectのsystem promptへ貼り付けるか、会話の先頭に追加する手順を示している。対応OSや必要バージョンはREADME本文に記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Skills system向けのREADME記載手順は `git clone https://github.com/SnailSploit/claude-red ~/.claude/skills/claude-red`。単一カテゴリを取得する手順として、sparse clone後に `git sparse-checkout set Skills/web Skills/active-directory` も掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
