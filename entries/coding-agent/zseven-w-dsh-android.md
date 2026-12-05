---
name: "DSH Android"
genre: "coding-agent"
url: "https://github.com/ZSeven-W/dsh-android"
repo: "ZSeven-W/dsh-android"
license: "MIT"
stars: 365
language: "TypeScript"
created: "2026-08-21"
updated: "2026-11-10"
forks: 37
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 29
size_kb: 2730
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:22:36.876855+00:00"
---

# DSH Android

> 出典の確認日時: 2026-11-22 13:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- DeepSeek Harnessの会話からadbでAndroid端末を操作するプラグインです。READMEでは、端末一覧、起動・終了、スクリーンショット、タップ・文字入力・スワイプ、アプリ一覧・起動、uiautomatorによるUIツリー取得と要素操作、Vision OCRによるテキスト検索・タップ、logcat・プロセス・メモリ情報の取得、Gradleプロジェクトのビルド・APKインストール・起動など20種類のツールを説明しています。エミュレーターとUSB接続端末は同じadb経路で扱うとされています。

## 目的・背景

- Android端末をHarnessの会話内に表示・操作し、エージェントによるUI操作やアプリ開発の確認に利用するためのプラグインです。READMEによると、端末画面のライブストリームを会話画面のパネルに表示し、パネルからタップ、ドラッグ、回転、Back/Home/Recents操作を行えます。

## 依存関係

- READMEに記載された前提はDeepSeek Harnessとadbです。GradleプロジェクトのビルドにはプロジェクトのGradle設定を使い、README記載のコマンドは`./gradlew assembleDebug`です。OCR・Vision機能は利用するモデルの画像対応に依存するとされています。

## 実行条件

- npmパッケージ名は`@zseven-w/dsh-android`、README記載のプラグインリリースは`0.1.0-rc.13`、テスト対象として記載されたHarness版は`0.1.5-rc.1`です。adbから認識できるAndroid端末またはAVDが必要です。READMEは画像対応モデルの場合に画面キャプチャを画像として扱えると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に沿うと、Harnessにプラグインを導入し、adbで認識される端末またはAVDを用意して`android_devices`で端末を確認します。`android_boot`にオンライン端末のserialまたはAVD名を渡してストリームを開始し、画面操作には`android_interact`、UI要素指定には`android_ui_tree`と`android_tap_element`、Gradleアプリのビルド・インストール・起動には`android_build_run`を使います。

## 変更履歴

- 2026-12-05: 初回登録
