---
name: "react-native-menus"
genre: "other"
url: "https://github.com/sbaiahmed1/react-native-menus"
repo: "sbaiahmed1/react-native-menus"
license: "MIT"
stars: 36
language: "TypeScript"
created: "2025-10-13"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 87
commit_cadence: "daily"
commits_90d: 87
size_kb: 14984
archived: false
flags: ["unverified"]
risk_notes: "投稿はv1.0.0の説明だが、添付READMEには現行ブランチの未リリース機能が含まれると明記されている。v1.0.0固有の仕様として扱わず、対象版の詳細は不明。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137541918628130938"]
fetched_at: "2026-12-28T15:12:56.051777+00:00"
---

# react-native-menus

## 出来ること

- READMEによると、`MenuView`と型付きメニュー項目を使い、iOS・Android・Webでメニューを定義できます。選択状態をReact側で管理する複数選択、サブメニュー、検索、非同期項目などを説明しています。Webではキーボード操作や制御された選択にも対応すると記載されています。

## 目的・背景

- 既存のボタンなどのトリガーを保ちながら、複数プラットフォームでメニュー定義と選択処理を共有することを目的としています。これらはREADMEに記載された機能説明で、独立した実機検証はしていません。

## 依存関係

- READMEはReact Nativeを前提とし、WebではReact Native WebとReact 18以降に対応するreact-domの一致したバージョンを導入するよう案内しています。iOS・Android版にはFabricとネイティブコードが含まれます。

## 実行条件

- READMEの導入案内では、iOS・Androidはインストール後にアプリの再ビルドが必要です。iOSはCocoaPodsまたはSwiftPMの手順があり、Androidはautolinkingを利用します。ネイティブExpoアプリではDevelopment Buildが必要で、Expo Goには含まれません。Webのカスタムbundlerでは`react-native`を`react-native-web`へaliasし、browser export conditionを有効にします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、`npm install react-native-menus`で導入し、`MenuView`でトリガーを囲みます。項目に安定したidentifierを付け、`selectedIdentifier`にReact stateを渡し、`onMenuSelect`の`nativeEvent.identifier`で選択状態を更新します。iOS・Androidでは別途再ビルドが必要です。

## 変更履歴

- 2026-12-28: 初回登録
