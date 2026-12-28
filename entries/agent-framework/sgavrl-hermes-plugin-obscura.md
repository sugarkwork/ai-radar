---
name: "hermes-plugin-obscura"
genre: "agent-framework"
url: "https://github.com/SGavrl/hermes-plugin-obscura"
repo: "SGavrl/hermes-plugin-obscura"
license: "Apache-2.0"
stars: 64
language: "Python"
created: "2026-07-01"
updated: "2026-12-04"
forks: 12
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 48
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130512820752031817"]
fetched_at: "2026-12-28T23:17:41.738759+00:00"
---

# hermes-plugin-obscura

## 出来ること

- HermesのブラウザータスクをRust製ヘッドレスブラウザーObscura経由で実行するプラグイン。ローカルでObscuraを起動する方式と、既存のObscuraサーバーへ接続する方式がある。READMEによるとChrome/Chromiumを起動せず、Chrome DevTools Protocol経由で既存のHermesブラウザーツールを利用できる。任意設定でstealthモード、CookieとlocalStorageのプロファイル別保存にも対応する。これらはREADMEの説明であり、独立した実機検証は未実施。

## 目的・背景

- HermesのブラウザープロバイダーとしてObscuraを接続し、Hermes本体のファイルを変更せずにブラウザー実行エンジンを切り替える。

## 依存関係

- HermesとObscuraが必要。ローカル方式ではObscuraバイナリーをPATHに置くかOBSCURA_BINで指定する。リモート方式では稼働中のObscuraサーバーを用意し、OBSCURA_CDP_URLで接続先を指定する。

## 実行条件

- READMEにはOSや対応バージョンの明記がない。リモート方式ではCDPエンドポイントに組み込み認証がないため、loopbackまたは信頼できるプライベートネットワーク内に置くようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル方式では、Obscuraバイナリーを用意してPATHに置くかOBSCURA_BINを設定し、`hermes plugins install SGavrl/hermes-plugin-obscura --enable`を実行する。次にHermesのconfig.yamlで`browser.cloud_provider: "obscura"`を設定する。リモート方式ではObscuraサーバーを別途起動し、Hermesの.envにOBSCURA_CDP_URLを設定する。READMEではOBSCURA_BINとOBSCURA_CDP_URLは任意の代替設定であり、Hermesのprovider setup画面ではなく手動設定するよう記載されている。

## 変更履歴

- 2026-12-28: 初回登録
