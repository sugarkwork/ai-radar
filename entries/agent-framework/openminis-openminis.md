---
name: "OpenMinis"
genre: "agent-framework"
url: "https://github.com/OpenMinis/OpenMinis"
repo: "OpenMinis/OpenMinis"
license: "GPL-3.0"
stars: 6915
language: "Swift"
created: "2026-04-25"
updated: "2026-12-29"
forks: 947
open_issues: 266
commits_30d: 22
commit_cadence: "daily"
commits_90d: 43
size_kb: 69399
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明・利用例は作者による記述で、独立した実機検証ではありません。対応モデルの詳細、アカウント/APIキー等の条件はプロバイダーごとにREADME記載の範囲を確認してください。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138042433934172443"]
fetched_at: "2026-12-31T21:51:52.409388+00:00"
---

# OpenMinis

## 出来ること

- 作者のREADMEによると、Claude、GPT、Geminiなどのモデルを自分のAPIキーまたはアカウントサインインで利用し、端末内のサンドボックス化されたAlpine Linux環境でスクリプトや実ファイルを扱えます。ブラウザー操作、Health・Calendar・Reminders等の端末機能との連携、スキル、セッション間の永続メモリー、ワークスペースにも対応すると説明されています。

## 目的・背景

- 作者は、主要モデルをネイティブなモバイル体験に統合し、端末上のLinuxシェル、ブラウザー自動化、拡張可能なスキル、永続メモリー、システム連携を提供する個人向けAIエージェントと説明しています。

## 依存関係

- ソースビルドでは、iOS向けにGo 1.25以降、Xcode Metal Toolchain、Android向けにNDK r28以降、Go 1.25以降、gomobileが必要とREADMEに記載されています。依存コンポーネントにはiSH、PRoot、FFmpeg、LAME、rclone、Alpine rootfsが含まれ、ビルド時にソースから構築します。

## 実行条件

- READMEではiOSとAndroidを対象としています。iOSのビルドにはXcodeとMetal Toolchainが必要で、AndroidのビルドにはNDK r28以降、Go 1.25以降、gomobileが必要です。アプリ利用時に必要なOSバージョンの詳細は提示されたREADME抜粋から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソースビルド概要は、`git clone --recurse-submodules https://github.com/OpenMinis/OpenMinis.git`で取得してから、iOSではLAME、FFmpeg、iSH、Alpine rootfs、rcloneを順にビルドし、Xcodeプロジェクトを開きます。AndroidではPRootとsandboxを準備し、rcloneをビルドして配置した後、`./gradlew :app:assembleDebug`を実行します。詳細はREADMEが案内する`BUILDING.md`を参照してください。

## 変更履歴

- 2026-12-31: 初回登録
