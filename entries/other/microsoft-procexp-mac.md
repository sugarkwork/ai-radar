---
name: "Sysinternals Process Explorer for Mac"
genre: "other"
url: "https://github.com/microsoft/Procexp-Mac"
repo: "microsoft/Procexp-Mac"
license: "unknown"
stars: 1091
language: "Swift"
created: "2026-07-06"
updated: "2026-11-23"
forks: 35
open_issues: 10
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 8
size_kb: 2263
archived: false
flags: ["unverified"]
risk_notes: "READMEでライセンスの記載を確認できず、API利用条件なども不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/awe0_io/status/2120795157263999142"]
fetched_at: "2026-12-06T05:44:22.528585+00:00"
---

# Sysinternals Process Explorer for Mac

## 出来ること

- READMEによると、ライブプロセスツリー、DLL・イメージ・ハンドル・スレッドの一覧、プロセス詳細、TCP/IP情報、署名情報、VirusTotal連携、システム情報と各種性能グラフを備える。Apple Siliconでは性能コアと効率コアを表示・色分けする。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、Windows版Sysinternals Process Explorerの主要な使用体験をmacOS向けに実装したアプリと説明している。

## 依存関係

- README記載: Swift、SwiftUI、AppKitを使用。データ取得にはlibproc、sysctl、Mach host statistics、Security.framework、IOKit、Metalなどの公開macOS APIを利用し、特権ヘルパーは任意。プロジェクト再生成にはxcodegenが必要。

## 実行条件

- README記載: GUIアプリの対象はmacOS 14以降。現在のプロジェクト設定ではXcode 26.6以降を推奨し、Swift 5.9以降が必要。特権ヘルパーを使う場合は、安定した非ad-hoc署名とシステム設定でのユーザー承認が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDebugビルド手順: `brew install xcodegen`（未導入の場合）、`xcodegen generate`、`xcodebuild -scheme ProcexpMac -configuration Debug build`。生成したアプリはXcode DerivedData配下に出力される。手順の実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-06: 初回登録
