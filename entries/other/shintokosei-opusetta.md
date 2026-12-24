---
name: "Opusetta"
genre: "other"
url: "https://github.com/ShintoKosei/Opusetta"
repo: "ShintoKosei/Opusetta"
license: "unknown"
stars: 1250
language: "Kotlin"
created: "2026-12-11"
updated: "2026-12-23"
forks: 118
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 30
size_kb: 1165
archived: false
flags: ["malicious", "unverified"]
risk_notes: "READMEはアプリごとの端末・ネットワーク環境シグナル偽装、プロキシ/VPN痕跡の隠蔽、起動前の漏えい防止を掲げている。これらはサービス側の環境判定や不正対策の回避に転用され得る。 READMEによると、公開リポジトリには管理UI・データ層と入口スタブが含まれる一方、環境信号の隔離と起動前ネットワークガードを担う実行時コアは非公開で、公式APKは私有ビルドで作成される。公開ソースだけで投稿記載の全機能を再現できるか、また機能の実動作は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Chenfacai0/status/2135891202511872282"]
fetched_at: "2026-12-24T13:13:57.983887+00:00"
---

# Opusetta

## 出来ること

- READMEでは、LSPosed向けAndroid環境設定モジュールとして、アプリ単位で通信事業者/SIM、時区、言語、位置情報、端末モデル、ANDROID_ID、Wi-Fi、ネットワーク等を設定できると説明している。起動前ネットワークガード、本機IP・環境チェック、地区プリセット、設定のJSON入出力も挙げている。これらは作者の説明で、独立した実機検証結果ではない。

## 目的・背景

- READMEは、地区や環境シグナルに敏感なクライアント向けに、端末環境をアプリごとに設定するモジュールと説明している。公開範囲はOpen-Core構成で、管理UI・設定モデル等を公開し、実行時の環境信号隔離コアと起動前ネットワークガードは非公開としている。

## 依存関係

- README記載の実行基盤はlibxposed API 102とLSPosedまたはVector管理器。公開管理端末のビルドにはJDK 21とAndroid SDK API 37.2が必要。

## 実行条件

- README記載ではAndroid minSdk 27、targetSdk 36。LSPosedまたはVectorでモジュールを有効化し、対象アプリをスコープに指定して使用する。公開リポジトリのビルドはpublicHook入口スタブを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、GitHub ReleasesまたはLSPosedモジュールリポジトリから公式APKを入手し、libxposed API 102対応のLSPosedまたはVectorで有効化して対象アプリを選択する。その後、アプリ内でIP・環境チェックを行い、出口IPに合う偽装地区を選び、必要に応じて起動前ガードやアプリ別設定を行って対象アプリを再起動する。公開ソースから管理端末をビルドする場合はJDK 21とAndroid SDK API 37.2を用意し、README記載のGradleコマンドを実行する。

## 変更履歴

- 2026-12-24: 初回登録
