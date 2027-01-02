---
name: "hermes-obscura"
genre: "agent-framework"
url: "https://github.com/jags111/hermes-obscura"
repo: "jags111/hermes-obscura"
license: "MIT"
stars: 4
language: "Python"
created: "2026-12-02"
updated: "2026-12-02"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 15
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2130150500964139141"]
fetched_at: "2027-01-02T07:56:50.133967+00:00"
---

# hermes-obscura

## 出来ること

- Hermes Agentの`browser_exec`からObscuraを操作し、Chromiumや有料クラウドブラウザの代わりに使う。READMEによると、既定のspawnモードではHermesの各ブラウザーセッション用にObscuraサーバーを起動し、セッション終了時などに停止する。attachモードでは既存サーバーへ接続する。ObscuraはChromiumではなく、レイアウトとWeb APIの対応は一部に限られる。

## 目的・背景

- Hermes Agentのブラウザ操作先として、CDPエンドポイントを持つヘッドレスRust/V8ブラウザObscuraを利用するためのバックエンド。

## 依存関係

- Hermes AgentとObscuraバイナリが必要。Obscura自体のライセンスはREADMEにApache-2.0と記載。

## 実行条件

- READMEにはLinuxとWindowsでのユニットテスト実行、Obscura実サーバーを使う統合テストの例がある。Obscura実行ファイルは設定値、環境変数、Scoop関連パス、Cargo/local bin、`$HERMES_HOME/bin`、PATHの順で探索される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`hermes plugins install jags111/hermes-obscura --enable`を実行し、`hermes config set browser.cloud_provider obscura`で選択する。Chromiumへ戻す場合は`browser.cloud_provider local`。手動導入ではプラグインを`$HERMES_HOME/plugins/obscura`へcloneして`hermes plugins enable obscura`を実行する。

## 変更履歴

- 2027-01-02: 初回登録
