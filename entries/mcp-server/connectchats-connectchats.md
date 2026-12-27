---
name: "ConnectChats"
genre: "mcp-server"
url: "https://github.com/ConnectChats/ConnectChats"
repo: "ConnectChats/ConnectChats"
license: "MIT"
stars: 337
language: "Go"
created: "2026-12-03"
updated: "2026-12-25"
forks: 20
open_issues: 7
commits_30d: 38
commit_cadence: "daily"
commits_90d: 38
size_kb: 1670
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス値はMITだが、READMEのバッジはMIT and AGPL-3.0と表示。README抜粋では各ライセンスの適用対象を確定できない。 READMEのライセンス表示は「MIT and AGPL-3.0」ですが、GitHub APIのリポジトリライセンス値はMITです。適用範囲を確定できません。提示されたREADME本文は末尾が途中で切れているため、依存関係・実行条件の全容も確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TheArthiAI/status/2131943968695079304"]
fetched_at: "2026-12-27T05:54:49.693579+00:00"
---

# ConnectChats

## 出来ること

- READMEによると、WhatsApp、Telegram、Slackなどのチャットを接続し、AIアプリから会話を検索して見逃した内容の要約を尋ねられます。自己ホスト版では、ChatGPT、Claude、Gemini、CursorなどのAIアプリがMCP経由でメッセージを一覧・閲覧・検索すると説明されています。READMEは、選択したチャットの共有、返信案の作成など hosted service の機能にも言及しています。

## 目的・背景

- READMEでは、チャットに埋もれた決定事項を探したり、見逃した内容を把握したりするためのAIアシスタント用プラグインと説明されています。

## 依存関係

- READMEに記載された範囲では、バックエンドはGo、WorkerはCloudflare Workers上のTypeScriptです。自己ホスト版はPostgresデータベースを使うと説明されています。提示されたREADME本文が途中で切れているため、完全な依存関係一覧は確認できません。

## 実行条件

- READMEには、Render、Heroku、DigitalOceanへのワンクリック自己ホストと、ローカルでの `docker compose up` が記載されています。自己ホスト版の詳細は `selfhost/README.md` に案内されています。必要なバージョンや詳細な環境条件は、提示された本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにあるデプロイ先のボタンから自己ホスト版をデプロイするか、ローカルでは `docker compose up` を実行します。ダッシュボードでパスキーを作成し、チャットアプリを接続してAIアプリから利用する流れが案内されています。

## 変更履歴

- 2026-12-27: 初回登録
