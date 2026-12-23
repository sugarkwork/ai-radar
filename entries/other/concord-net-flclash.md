---
name: "FlClash"
genre: "other"
url: "https://github.com/concord-net/FlClash"
repo: "concord-net/FlClash"
license: "GPL-3.0"
stars: 72612
language: "Dart"
created: "2023-08-15"
updated: "2026-12-23"
forks: 4851
open_issues: 181
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 101655
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿者はFlClashの内核をMihomo（Clash Meta）と説明しているが、公式READMEはConcord coreと記載している。 投稿者は内核をMihomo（Clash Meta）と説明しているが、公式READMEはConcord coreと記載しているため、内核に関する投稿者の説明は採用していない。README記載の利用手順は実機で未検証。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/bkdgiffug/status/2122970061694489046"]
fetched_at: "2026-12-23T19:41:05.834384+00:00"
---

# FlClash

## 出来ること

- 公式READMEによると、Android、Windows、macOS、Linux向けのプロキシクライアント。Concord coreを使い、ルールルーティング、プロキシグループ、レイテンシテスト、システムプロキシ、TUNモードに対応する。サブスクリプションリンクまたはファイルからプロファイルを読み込み、接続、リクエスト、DNSクエリ、ログを表示できる。投稿者も複数OS対応、設定の取り込み、ルール・グローバル・直接接続モード、通信状況の表示を紹介しているが、内核をMihomo（Clash Meta）とする説明は公式READMEのConcord coreという記載と異なる。

## 目的・背景

- 公式READMEは、シンプルに使えるオープンソース・広告なしのマルチプラットフォームプロキシクライアントと説明している。投稿者は、Clash設定を扱うクライアントとして推薦している。

## 依存関係

- ソースからビルドする場合、Flutter 3.50（リリースビルドは3.50.3）、Go 1.27、rustup経由のRustが必要。AndroidにはAndroid SDKとNDKが必要。WindowsにはGCC（MinGW-w64）が必要で、インストーラー作成にはInno Setup 6が必要。macOSにはXcodeとNode.jsが必要。LinuxはDebianまたはUbuntuを対象とし、ビルドスクリプトがaptでビルドパッケージを導入しappimagetoolを取得する。

## 実行条件

- 配布パッケージはAndroid、Windows 10以降、macOS 12以降、Linux向け。デスクトップにはx64とARM64ビルドがある。macOS版は未 notarized で、初回起動時にREADME記載の隔離属性解除コマンドを実行するか、システム設定の「Open Anyway」を選ぶ必要がある。LinuxのトレイアイコンはStatusNotifierItemで、GNOMEではAppIndicator and KStatusNotifierItem Support拡張が必要。無人環境で初回起動する場合は、アプリ環境にFLCLASH_ACCEPT_DISCLAIMER=1を設定するようREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の利用方法：サブスクリプションリンクをURLエンコードし、`clash://install-config?url=<URL-encoded subscription link>`形式のリンクを開く。`clashmeta://`と`flclash://`も同様に利用できる。Androidの自動化アプリからは`com.follow.clash.action.START`、`STOP`、`TOGGLE`のアクションを起動でき、adbでは`adb shell am start -a com.follow.clash.action.TOGGLE`を実行する。実機での動作は未検証。

## 変更履歴

- 2026-12-23: 初回登録
