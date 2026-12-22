---
name: "Postiz Agent"
genre: "agent-framework"
url: "https://github.com/gitroomhq/postiz-agent"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿ではGrok Botと代理を使うチーム構成の一部として紹介されるが、READMEはClaude CodeとCursorのプラグインについてMCPを登録しないと明記している。すべての連携で同じMCP構成が使えるとはいえない。 ライセンスは取得済み情報では不明。README上では連携方式がプラグインごとに異なり、Claude CodeとCursorのプラグインはMCPサーバーを登録しない。投稿には認証が必要。 GitHub APIでライセンスを確認できていません。"
repo: "gitroomhq/postiz-agent"
stars: 628
forks: 141
open_issues: 15
size_kb: 283
language: "TypeScript"
created: "2026-02-14"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 16
commits_90d: 58
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2134503307658076505"]
fetched_at: "2026-12-21T10:17:04.085811+00:00"
---

# Postiz Agent

## 出来ること

- Postiz APIをCLIから操作し、接続済みSNSの一覧取得、投稿予約、下書き作成、画像・動画の添付、複数SNSへの投稿を行う。Grok BuildとGemini CLIの連携にはホスト型MCPを利用できる。Claude CodeとCursorのプラグインはスキルとCLIを利用する。

## 目的・背景

- AIエージェントからSNS投稿の管理と予約を操作するための連携リポジトリ。READMEではCLIによるPostiz API操作と、各エージェントへのスキル・プラグイン導入方法を説明している。

## 依存関係

- CLIの導入にはnpmまたはpnpmを使用する。CursorやGemini CLIで画像・動画を投稿する場合、READMEはPostiz CLIのインストールを案内している。連携先に応じて対応エージェントが必要。

## 実行条件

- PostizのOAuth2デバイスフローまたはAPIキーで認証する。両方ある場合はOAuth2認証情報が優先される。OAuth2ログイン時の認証情報は ~/.postiz/credentials.json に保存される。対応OSの明示は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI手順に従い `npm install -g postiz` を実行し、`postiz auth:login` で認証する。`postiz auth:status` で認証状態を確認し、`postiz integrations:list` で投稿先IDを取得する。予約には `postiz posts:create -c "Content" -s "2027-01-01T12:00:00Z" -i "integration-id"` の日時とIDを置き換えて使用する。下書きにする場合は `-t draft` を追加する。投稿予約は実際の公開につながるため、内容と投稿先を確認してから実行する。

## 変更履歴

- 2026-12-22: 初回登録
