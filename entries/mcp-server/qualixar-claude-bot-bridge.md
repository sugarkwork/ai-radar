---
name: "Claude Bot Bridge"
genre: "mcp-server"
url: "https://github.com/qualixar/claude-bot-bridge"
repo: "qualixar/claude-bot-bridge"
license: "AGPL-3.0"
stars: 2
language: "Swift"
created: "2026-11-20"
updated: "2026-11-21"
forks: 0
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 10824
archived: false
flags: ["unverified"]
risk_notes: "READMEではMuseデスクトップアプリを使うbridgeの実行環境はmacOSとされ、投稿抜粋の「Mac / Windowsでローカルソフトを操作」とは一致しません。商用ライセンスの条件はREADMEに詳細がなく不明です。README記載の動作例は作者の説明で、独立した実機検証ではありません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138305361358606712"]
fetched_at: "2027-01-01T00:19:01.219061+00:00"
---

# Claude Bot Bridge

## 出来ること

- Claude CodeからMuseデスクトップアプリへ短い質問を送り、回答をClaude Codeに返すMCP連携を提供します。長めの作業はセルフホストのタスクボードに登録し、Museが定期的に確認して結果を返す構成です。READMEではMuse 12.1および13.1で確認したと記載されています。

## 目的・背景

- Claude Codeを作業の指揮役に保ち、Museにライブ検索の回答や離席中に進む作業を依頼する設計です。

## 依存関係

- README記載のMuse用プラグインにはMac、Node.js 20以降、Museデスクトップアプリが必要です。helperを自分でビルドする場合はXcode Command Line Toolsが必要です。タスクボードはCloudflare Workers、Docker、自前のMacなどでホストできると記載されています。

## 実行条件

- 直接チャット連携ではMuseを起動し、利用するチャットを開いた状態にします。Macを起動・ロック解除状態に保ち、Claude Codeを実行するアプリにmacOSのAccessibility権限を付与します。READMEはbridgeをmacOS向けとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、`claude plugin marketplace add qualixar/claude-bot-bridge`、`claude plugin install bot-bridge@claude-bot-bridge`を実行し、Claude Code内で`/bot-bridge:setup`を実行します。必要なAccessibility権限を付与してアプリを再起動し、Museを開いた状態でClaude Codeから質問します。

## 変更履歴

- 2027-01-01: 初回登録
