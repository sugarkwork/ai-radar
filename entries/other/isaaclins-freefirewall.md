---
name: "FreeFirewall"
genre: "other"
url: "https://github.com/isaaclins/freefirewall"
repo: "isaaclins/freefirewall"
license: "MIT"
language: "Swift"
created: "2026-08-12"
updated: "2026-12-26"
forks: 20
open_issues: 19
archived: false
stars: 119
size_kb: 34077
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ner0__chan/status/2137165074787889403"]
fetched_at: "2026-12-27T14:07:54.012442+00:00"
---

# FreeFirewall

## 出来ること

- macOS上でアプリごとの通信をフィルタリングし、通信先の確認、ルール管理、接続アラートなどを提供するファイアウォールです。READMEでは、配布版はNetwork System Extensionを含む「firewall build」と説明されています。

## 目的・背景

- READMEによると、macOS標準ファイアウォールは受信通信を扱う一方、送信通信の可視化・制御には対応しないため、FreeFirewallはアプリごとのフィルタリングや通信の監視を提供します。機能や比較上の評価は作者の説明に基づきます。

## 依存関係

- ソースからビルドする場合、READMEの手順ではXcodeGenとXcodeを使用します。配布版のファイアウォールビルドには、アプリと拡張機能用のDeveloper ID provisioning profileおよびDeveloper ID署名が必要です。

## 実行条件

- README記載の配布版はmacOS 13以降に対応し、Apple SiliconとIntel向けのuniversal buildです。初回起動時にヘルパーのバックグラウンド実行とネットワークシステム拡張の許可が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順では、リリースページから`.dmg`を取得して開き、FreeFirewallをApplicationsへ移動します。起動後、System Settings > General > Login Items & Extensionsでヘルパーのバックグラウンド実行を許可し、macOSから求められたらネットワークシステム拡張も許可します。

## 変更履歴

- 2026-12-27: 初回登録
