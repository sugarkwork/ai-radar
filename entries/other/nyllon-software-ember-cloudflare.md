---
name: "Ember"
genre: "other"
url: "https://github.com/NYLLON-SOFTWARE/ember-cloudflare"
repo: "NYLLON-SOFTWARE/ember-cloudflare"
stars: 1359
forks: 176
open_issues: 45
size_kb: 26259
language: "TypeScript"
created: "2026-10-12"
updated: "2026-11-28"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/neuronxwhite/status/2120095719361245457"]
fetched_at: "2026-11-28T09:37:21.094825+00:00"
---

# Ember

## 出来ること

- ルーム・DM・スレッドでのリアルタイムチャット、最大250 MBのファイル共有、検索、最大50人の音声・ビデオ・画面共有ハドルに対応するとREADMEに記載されています。Slack互換のincoming webhookで既存の通知ボットを接続でき、任意のAIエージェントやMCPサーバーも設定できます。

## 目的・背景

- チームのチャットを自分のCloudflareアカウントで運用するためのアプリです。READMEは、メッセージとファイルを自分のアカウントに保持し、席数ごとの料金を避けられることを目的として説明しています。

## 依存関係

- Cloudflare上で動作し、READMEではメッセージにDurable Objects、ファイルにR2を使用すると説明しています。ハドルにはCloudflare Realtime SFUのアプリキーが必要です。AI機能はCloudflare AI Gateway経由のClaude・GPT・Grok、またはWorkers AIのモデルを選択できます。

## 実行条件

- READMEの説明ではCloudflareアカウント上で運用し、ワンクリックデプロイが可能です。ハドルとAI機能はそれぞれ管理者による有効化が必要です。セルフホスト手順へのリンクもありますが、具体的な手順は今回確認したREADME抜粋には含まれていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCloudflareデプロイボタンからデプロイできます。ハドルを利用する場合はRealtime SFUアプリのキーを設定し、AIを利用する場合はAI GatewayまたはWorkers AIのモデルを選択します。

## 変更履歴

- 2026-12-04: 初回登録
