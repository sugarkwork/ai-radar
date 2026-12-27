---
name: "Device Hub Pro"
genre: "other"
url: "https://github.com/gitemre/device-hub-pro"
repo: "gitemre/device-hub-pro"
license: "MIT"
stars: 224
language: "Swift"
created: "2026-10-06"
updated: "2026-12-23"
forks: 24
open_issues: 3
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 56
size_kb: 35922
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明に基づく登録で、独立した実機検証は未確認。iOSの一部機能はAppleのprivate interfaceを使い、macOSまたはXcodeの更新で一時的に動作しなくなる場合があるとREADMEに記載。シミュレーターのタッチ・キーボード操作にはXcode 27（macOS 26.6以降）が必要で、それより古いXcodeでは表示のみ。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124904559143268389"]
fetched_at: "2026-12-27T14:54:01.979142+00:00"
---

# Device Hub Pro

## 出来ること

- READMEによると、Android・iOSのシミュレーターと実機をMac上で一覧表示し、画面を最大60 fpsでミラーしてクリック、文字入力、画面回転、ハードウェアボタン操作ができる。ダークモード、文字サイズ、ネットワーク、バッテリー、位置情報、言語などの設定変更、スクリーンショット・画面録画、ログ・クラッシュレポート確認、アプリのドラッグ＆ドロップインストールにも対応すると説明されている。

## 目的・背景

- 複数のAndroid・iOS端末やシミュレーターをMac上で並べて扱い、端末の切り替えや設定変更、アプリの確認を一つのアプリから行うためのツール。上記の機能説明はリポジトリREADMEに基づき、独立した動作検証は未確認。

## 依存関係

- ソースからビルドする場合はXcodeとSwift 6.1以降が必要。Android用ツールは初回起動時にアプリがセットアップするとREADMEに記載。

## 実行条件

- macOS 15以降のApple silicon Macが必要。iOSシミュレーターのタッチ・キーボード操作はXcode 27（macOS 26.6以降）で検証済みとREADMEに記載され、それより古いXcodeではシミュレーター表示のみ。実機iPhoneの利用は任意で、XcodeでのペアリングとDeveloper Modeが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、GitHub Releasesから最新の.dmgをダウンロードし、Device Hub ProをApplicationsへドラッグして起動する。ソースからビルドする場合は、リポジトリを取得して`swift build`を実行し、`.build/debug/DeviceHubPro`を起動する。

## 変更履歴

- 2026-12-27: 初回登録
