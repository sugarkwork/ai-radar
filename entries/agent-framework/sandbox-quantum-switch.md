---
name: "Agent Switch"
genre: "agent-framework"
url: "https://github.com/sandbox-quantum/switch"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはライセンスをApache 2.0 + Commons Clauseと表示している。GitHub APIのライセンス判定はunknown。利用制限の詳細はLICENSEの確認が必要。Switch Cloudの無料計算資源はベータ期間中の提供とされ、モデル提供元の認証情報は別途必要。 GitHub APIでライセンスを確認できていません。"
repo: "sandbox-quantum/switch"
stars: 5493
forks: 451
open_issues: 560
size_kb: 146168
language: "Python"
created: "2026-07-16"
updated: "2026-12-23"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RealMarvelX/status/2133912414416437715"]
fetched_at: "2026-12-23T11:39:28.191351+00:00"
---

# Agent Switch

## 出来ること

- READMEによると、Slack、Microsoft Teams、Discord、Telegram、Mattermostのチャンネルで人とAIエージェントが会話を共有できる。Claude Code、Codex、Cursor、OpenCodeなどを参加させ、役割、指示、コネクター、アクセス権を設定できる。

## 目的・背景

- 個別に使うコーディングエージェントをチームの会話に参加させ、レビューや不具合対応などの文脈を共有するための仕組み。READMEでは、不具合の切り分けから人による承認までを複数の担当に分ける例を紹介している。

## 依存関係

- READMEではSwitch Cloud上のエージェントにも、利用するモデル提供元のサインインまたはキーが必要とされている。ソースから構築する際の依存パッケージは添付READMEの取得範囲では確認できない。

## 実行条件

- Switch Cloudまたはローカル実行を選択できる。Consoleの配布先としてmacOS（Apple Silicon、Intel）、Windows x64、Linux（x64、ARM64）が掲載されている。Cloudの無料計算資源はベータ期間に限ると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルではREADMEのInstall Switch ConsoleからOSに合う配布物を選び、起動時にOn this computerを選択する。Cloudではapp.switch-hosted.comから登録し、チームを招待してメッセージングアプリを接続する手順が案内されている。

## 変更履歴

- 2026-12-23: 初回登録
