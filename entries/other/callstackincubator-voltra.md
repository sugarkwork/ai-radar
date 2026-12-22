---
name: "Voltra"
genre: "other"
url: "https://github.com/callstackincubator/voltra"
repo: "callstackincubator/voltra"
stars: 877
forks: 53
open_issues: 47
size_kb: 17106
language: "TypeScript"
created: "2025-12-01"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 31
commits_90d: 72
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135306207393132822"]
fetched_at: "2026-12-22T17:38:00.791476+00:00"
---

# Voltra

## 出来ること

- React NativeのJSXから、iOSのLive Activities・Dynamic IslandレイアウトとAndroidのホーム画面ウィジェットを作成する。READMEはSwift/KotlinやXcode・Android StudioのUI作業なしで作成できると説明している。React Nativeのstyle propsと各プラットフォームのネイティブ修飾子を利用でき、iOSのActivityKit push tokenとAndroidのFCMによる更新にも対応するとREADMEに記載されている。

## 目的・背景

- ReactコンポーネントでiOS・Androidのネイティブ表示を作り、Fast Refreshを使った開発や設定プラグインによるネイティブ拡張ターゲットの構成を可能にすることを目的としている。これらはREADMEに記載されたプロジェクトの説明で、独立した実機検証結果ではない。

## 依存関係

- iOSは`@use-voltra/ios-client`、Androidは`@use-voltra/android-client`を利用する。Expo利用時はExpo Dev Clientが必要で、Expo Goは非対応とREADMEに記載されている。

## 実行条件

- Expo Dev Clientまたはbare React Nativeプロジェクトに対応するとREADMEに記載。iOS側はSwiftUI、Android側はJetpack Compose Glanceを使用する。詳細なOS・SDKバージョン条件は添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 必要なプラットフォームのクライアントをインストールする。例: `npm install @use-voltra/ios-client`、`npm install @use-voltra/android-client`。Expoでは`app.json`の`expo.plugins`に各クライアントの設定を追加し、iOSには`groupIdentifier`、Androidには`widgets`の`id`・`displayName`・`description`・`targetCellWidth`・`targetCellHeight`などを設定する。その後`npx expo prebuild --clean`を実行してネイティブ拡張ターゲットを生成する。詳細な手順はREADMEがリンクする公式ドキュメントを参照。

## 変更履歴

- 2026-12-22: 初回登録
