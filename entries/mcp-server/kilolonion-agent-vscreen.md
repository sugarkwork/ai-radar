---
name: "Agent-VScreen"
genre: "mcp-server"
url: "https://github.com/kilolonion/agent-vscreen"
repo: "kilolonion/agent-vscreen"
license: "MIT"
language: "Kotlin"
created: "2026-11-07"
updated: "2026-12-27"
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・要件・手順を掲載。独立した実機検証は未実施。"
stars: 352
forks: 51
open_issues: 3
size_kb: 122664
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/yttySs/status/2137009735773893088"]
fetched_at: "2026-12-27T09:05:44.442660+00:00"
---

# Agent-VScreen

## 出来ること

- Android端末上に見えない仮想ディスプレイを作り、エージェントが別アプリを開いて操作する。READMEでは、タップ、スワイプ、入力、キー操作と、操作ごとの画面確認に対応すると説明している。CLI、MCP、HTTPで接続できる。

## 目的・背景

- エージェントが別画面を使って作業している間も、利用者は端末のメイン画面を使える構成。浮動ウィンドウから操作状況を見たり、引き継いだり停止したりできるとREADMEに記載されている。

## 依存関係

- 利用にはAndroid 11以降と、Shizukuまたはroot権限が必要。ソースからビルドする場合はJDK 21とAndroid SDK（compileSdk 37）が必要。

## 実行条件

- README記載の対象はAndroid 11以降、arm64。Android 14以降を推奨。Shizukuを使う場合は再起動後に権限プロバイダーを再起動する必要がある。

対応言語: READMEは英語・中国語・日本語・スペイン語の版を案内している。これはREADMEの翻訳言語であり、アプリのUI対応言語を示すとは限らない。（出典: https://github.com/kilolonion/agent-vscreen）
日本語対応: READMEの日本語版が存在する。アプリUIの日本語対応は、この記載だけでは確認できない。（出典: https://github.com/kilolonion/agent-vscreen）

## 最短手順

- 1. 公式リリースからAPKを入手してインストールする。2. SetupでShizuku（または互換プロバイダー）かrootを選び、権限を付与する。3. 「Turn it on」でオーバーレイ等の権限を設定する。4. Connectからエージェントの実行場所と接続方式を選び、表示された接続メッセージをエージェントに渡す。

## 変更履歴

- 2026-12-27: 初回登録
