---
name: "muse-mcp-bridge"
genre: "mcp-server"
url: "https://github.com/alan8983/muse-mcp-bridge"
flags: ["unverified"]
risk_notes: "READMEの「What we learned about Muse」は作者による2026-12-06時点のプローブ報告です。コネクターの承認動作、スケジュール間隔、重複リクエスト等は独立に確認していません。READMEに対応言語の記載はありません。"
repo: "alan8983/muse-mcp-bridge"
stars: 23
forks: 8
open_issues: 8
size_kb: 39
language: "Python"
created: "2026-12-05"
updated: "2026-12-06"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138305361358606712"]
fetched_at: "2027-01-01T00:17:35.126766+00:00"
---

# muse-mcp-bridge

## 出来ること

- Claude Code、Gemini CLI、Meta Museの間で、直接接続なしにタスクを受け渡すMCP task inboxです。`post_task`で送信し、宛先側が`claim_task`で取得、`complete_task`で結果を返します。タスクの予約時刻、期限付きlease、重複投稿を抑えるkeyも扱います。

## 目的・背景

- READMEでは、直接つながっていないエージェント間で作業を渡すための小規模なinboxとして説明されています。Cloudflare Workers + D1版と、自前サーバーで動かすPython版があり、READMEは両版のツールと動作が同じとしています。

## 依存関係

- Cloudflare版はCloudflareアカウント、Workers、D1を利用します。手動デプロイ手順には`npm install`とWranglerを使用するコマンドがあります。Python版は標準ライブラリとSQLiteを使う単一ファイル構成とREADMEに記載されています。

## 実行条件

- Python版は常時稼働するマシン、HTTPS対応のリバースプロキシ、実ドメイン名を前提とし、例では`127.0.0.1:8787`で待ち受けます。READMEによるとMuseのcredential storeはIPを含むホスト名を拒否するため、実ドメイン名が必要です。認証には16文字以上のトークンを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCloudflare版はDeployボタンからデプロイし、`TOKENS`に`claude:<token>,muse:<token>`を設定します。Python版は`TOKENS="claude:<token>,muse:<token>" python3 server.py`で起動し、HTTPSリバースプロキシを設定します。その後、Claude CodeをHTTP MCPサーバーとして接続します。Muse側はチャットでカスタムコネクターと定期実行スケジュールの作成を依頼する手順がREADMEにあります。Museのスケジュールや承認動作についての記述は作者のプローブ報告です。

## 変更履歴

- 2027-01-01: 初回登録
