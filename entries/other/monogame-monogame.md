---
name: "MonoGame"
genre: "other"
url: "https://github.com/MonoGame/MonoGame"
repo: "MonoGame/MonoGame"
license: "unknown"
stars: 14751
language: "C#"
created: "2011-04-07"
updated: "2026-12-24"
forks: 3129
open_issues: 779
commits_30d: 28
commit_cadence: "daily"
commits_90d: 55
size_kb: 121191
archived: false
flags: ["unverified"]
risk_notes: "READMEではMicrosoft Public Licenseとされていますが、一部コードは例外とあり、個別の対象範囲はREADMEだけでは確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124133227078283266"]
fetched_at: "2026-12-26T12:45:01.112635+00:00"
---

# MonoGame

## 出来ること

- C#を使って、デスクトップPC、モバイル端末、ゲーム機向けのゲームを作る.NETフレームワーク。READMEではコンテンツパイプライン、エフェクトコンパイラー、コンテンツ処理用GUIエディターも案内されています。

## 目的・背景

- Microsoftの終了済みXNA Frameworkをオープンソースで再実装したプロジェクトです。

## 依存関係

- ソースからビルドする場合はサブモジュールを含めて取得し、対象プラットフォーム用のソリューションを開いてビルドする手順がREADMEにあります。詳しい前提条件はREADMEが案内するREQUIREMENTS.mdを参照してください。

## 実行条件

- README記載の対応環境はWindows 10（22H2以降）、Linux（glibc 2.27以降）、macOS 13以降、Android 6（API 23）以降、iOS/iPadOS 12.2以降。コンソールは登録開発者向けです。WebAssembly対応は3.8.7向けプレビューとして記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に沿って `git clone --recurse-submodules https://github.com/MonoGame/MonoGame.git` で取得し、`git submodule update --init` を実行。対象プラットフォーム用のソリューションを開いてフレームワークをビルドします。コンテンツパイプラインやツールをビルドする場合はToolsソリューションを開きます。

## 変更履歴

- 2026-12-26: 初回登録
