---
name: "OpenHaystack"
genre: "other"
url: "https://github.com/seemoo-lab/openhaystack"
flags: ["unverified"]
risk_notes: "作者は実験的でコードは未テストかつ不完全と明記。付属ファームウェアは固定公開鍵を送信するため、近隣の機器から追跡され得る。導入にはGatekeeperの一時無効化を伴い、Apple Mailの非公開API利用権限に依存する。Appleの公式製品ではない。"
repo: "seemoo-lab/openhaystack"
stars: 15266
forks: 793
open_issues: 147
size_kb: 9424
language: "Swift"
created: "2021-02-22"
updated: "2026-08-17"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/divid_lu49394/status/2134434969586106802"]
fetched_at: "2026-12-21T14:06:51.560216+00:00"
---

# OpenHaystack

## 出来ること

- 対応Bluetooth機器をアクセサリとして登録し、Find Myネットワーク経由の最新位置報告をmacOSアプリの地図に表示する。位置報告は公開鍵で暗号化され、Macの秘密鍵で復号する。

## 目的・背景

- TU Darmstadtの研究者によるFind Myのリバースエンジニアリングとセキュリティ分析から生まれた。BLE広告と暗号化された位置報告を利用する。

## 依存関係

- macOSアプリ、Apple Mail用プラグイン、対応機器用ファームウェア。位置報告の取得には認証済みAppleユーザーと起動中のMailが必要とREADMEに記載されている。ソースからのビルドにはXcodeを使用する。

## 実行条件

- READMEはmacOS 11を要求する。対応Bluetooth機器をUSB接続してアプリから展開できる。Linux機器には汎用HCIスクリプトの記載がある。現行macOSでの互換性は添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesから配布版を取得するか、Xcodeでビルドする。
2. アプリを開き、Mailプラグインを導入する。READMEの手順ではGatekeeperを一時無効化し、Mailのプラグイン管理画面で有効化してMailを再起動した後、Gatekeeperを再有効化する。実施前にセキュリティ上の影響を確認する。
3. アクセサリ名を入力して鍵ペアを生成する。
4. 所有・管理する対応機器をUSB接続し、Deployから機器を選ぶ。
5. Mailを開いたまま地図を確認する。作者によれば初回報告には最大30分かかる場合がある。更新ボタンで再取得できる。

## 変更履歴

- 2026-12-22: 初回登録
