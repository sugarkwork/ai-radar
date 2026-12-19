---
name: "OpenTrade"
genre: "finance-quant"
url: "https://github.com/OpenTradeOSS/OpenTrade"
repo: "OpenTradeOSS/OpenTrade"
license: "unknown"
stars: 271
language: "TypeScript"
created: "2026-06-28"
updated: "2026-11-26"
forks: 27
open_issues: 4
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 26
size_kb: 3499
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、エージェントは実口座で注文・取消を行う可能性があり、ソフトウェアは実験的で無保証です。動作や取引結果は独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/RoundtableSpace/status/2122007972578513235"]
fetched_at: "2026-12-19T15:28:27.487157+00:00"
---

# OpenTrade

## 出来ること

- READMEでは、macOSアプリ上でClaude CodeまたはCodexエージェントを動かし、Robinhoodの公式MCP経由で取引や市場調査を行う機能を説明しています。監視イベントやスケジュール、注文承認、エージェントごとの注文管理、バックグラウンドセッションを備えると記載されています。READMEの説明であり、機能の独立検証はしていません。

## 目的・背景

- エージェントによる取引や市場への反応を、利用者が設定するガードレール、監視、スケジュールのもとで実行するためのオープンソース取引ハーネスです。READMEは、実際の注文・取消が発生し得る実験的ソフトウェアで、金融・投資・取引助言ではないと明記しています。

## 依存関係

- 利用にはClaude CodeまたはCodexのCLIをインストールしてサインインし、エージェント経由でRobinhoodへの認証済みMCP接続を用意する必要があります。

## 実行条件

- README記載の通常インストールはApple Silicon搭載Macが必要です。WindowsとLinuxの対応は実験的なブランチとして案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: GitHub ReleasesからOpenTrade-arm64.dmgをダウンロードし、開いてOpenTradeをApplicationsへドラッグします。Claude CodeまたはCodexのCLIをインストールしてサインインし、Robinhood MCPの案内に従って認証済み接続を設定します。ここではインストールや取引の動作確認はしていません。

## 変更履歴

- 2026-12-19: 初回登録
