---
name: "React Native Reanimated"
genre: "3d-motion"
url: "https://github.com/software-mansion/react-native-reanimated"
flags: ["unverified"]
risk_notes: "個別のボタンの操作感や性能改善量はREADMEに具体的な記載がない。"
repo: "software-mansion/react-native-reanimated"
stars: 11154
forks: 1585
open_issues: 461
size_kb: 986011
language: "TypeScript"
created: "2018-04-25"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134967386491253160"]
fetched_at: "2026-12-21T12:58:28.545762+00:00"
---

# React Native Reanimated

## 出来ること

- ReanimatedはReact Nativeで滑らかなアニメーションやインタラクションを作るためのライブラリ。併設のWorkletsはReact NativeアプリでマルチスレッドのJavaScript実行を可能にする。

## 目的・背景

- ボタンなどの操作にアニメーションを組み込む際に利用できる。Software Mansionが両ライブラリを提供している。

## 依存関係

- Reanimatedには互換性のあるバージョンのWorkletsを使用する。Worklets単独の導入も可能。サードパーティライブラリをworklet関数内で使う場合はBundle Modeを有効化し、バージョンに応じた設定を確認する。

## 実行条件

- Reanimated 4.xとWorkletsはReact NativeのNew Architectureおよび最新の3バージョンをサポートする。旧アーキテクチャのアプリについてREADMEは移行または最新の3.xを利用する選択肢を示している。MITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. アプリのReact Nativeバージョンとアーキテクチャを確認する。
2. [Reanimated公式インストールガイド](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/getting-started/#installation)に従い、互換性のあるWorkletsとともに導入する。
3. APIの利用例は[公式ドキュメント](https://docs.swmansion.com/react-native-reanimated/)または[サンプルアプリ](https://github.com/software-mansion/react-native-reanimated/tree/main/apps/common-app)を参照する。

## 変更履歴

- 2026-12-22: 初回登録
