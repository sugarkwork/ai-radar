---
name: "Le Bureau des agents (The Agents' Office)"
genre: "agent-framework"
url: "https://github.com/devlikemasta/bureau-des-agents"
repo: "devlikemasta/bureau-des-agents"
license: "MIT"
stars: 77
language: "TypeScript"
created: "2026-10-14"
updated: "2026-10-14"
forks: 35
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 19224
archived: false
flags: ["unverified"]
risk_notes: "READMEではmacOSでテスト済み、Windows・Linuxは動作する見込みと記載。Windows・Linuxでの動作は未確認。利用者向けインターフェースはREADMEによると現在フランス語。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/dextune/status/2121106029316354462"]
fetched_at: "2026-12-10T00:33:52.796890+00:00"
---

# Le Bureau des agents (The Agents' Office)

## 出来ること

- Claude Codeの実際のサブエージェントが作業する様子を、ピクセルアートのオフィス内で表示する。READMEによると、Maxが依頼を読み、専門エージェントを呼び出し、エージェントごとの作業内容や報告を確認できる。作成したウェブサイトの表示やコード確認、過去のミッションの再生、画面撮影用のカメラ操作にも対応する。

## 目的・背景

- Claude Codeの作業と複数エージェントの進行状況を、操作可能なピクセルアートのオフィスとして見せるプロジェクト。READMEでは、無料・オープンソースで、利用者とともに改善することを掲げている。

## 依存関係

- README記載の実行要件はNode.js 22.18以上とClaude Code。Claude Codeをインストールし、アカウントに接続しておく必要がある。

## 実行条件

- READMEではmacOSでテスト済み。WindowsとLinuxは動作する見込みとされているが、確認済みとは記載されていない。ローカルで起動し、READMEによるとサーバーは127.0.0.1で待ち受ける。Claude Codeの利用に伴い、利用者のClaudeサブスクリプションを消費する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手動手順：1) Claude Codeをインストールしてアカウントに接続する。2) Node.js 22.18以上を用意する。3) `git clone https://github.com/devlikemasta/bureau-des-agents.git`、`cd bureau-des-agents`、`npm install`を実行する。4) `npm start`を実行し、ブラウザーで開く。停止するにはターミナルでCtrl+Cを押す。READMEには、Claude Codeに指定のインストール文を貼り付ける簡易手順も掲載されている。

## 変更履歴

- 2026-12-10: 初回登録
