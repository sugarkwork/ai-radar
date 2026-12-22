---
name: "apksim"
genre: "other"
url: "https://github.com/aglose/apksim"
repo: "aglose/apksim"
license: "Apache-2.0"
stars: 1006
language: "Java"
created: "2026-11-03"
updated: "2026-12-22"
forks: 79
open_issues: 52
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31245
archived: false
flags: ["unverified"]
risk_notes: "APKの対応範囲、記載された性能値、各機能の実用性は独立に確認していない。利用するアプリと環境で確認が必要。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2135285726170218538"]
fetched_at: "2026-12-22T10:28:14.350262+00:00"
---

# apksim

## 出来ること

- READMEでは、APKをエミュレーターやVMなしで単一プロセス内に起動し、MacのウィンドウやLinux CIで実行する用途を案内しています。手動操作やスクリプト、adbによる操作、Compose・Espresso・UiAutomatorの計装テスト、ブラウザー共有、UI確認、記録と再生などを挙げています。機能と性能の記述はREADMEの説明であり、ここでは独立実測として扱いません。

## 目的・背景

- READMEは、MacでのAPK確認、Linux CIでのAndroidデバイステスト、ブラウザー経由のビルド共有を主な用途として説明しています。

## 依存関係

- READMEの互換性確認コマンド `apksim compat app-debug.apk` にはPython 3が必要と記載されています。ほかの依存関係はこのREADME抜粋から確認できません。

## 実行条件

- README記載では、MacはApple Silicon、Linux CIはDocker上のx86_64またはarm64に対応し、KVM不要です。Homebrewで導入する手順はMac向けに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Macでは `brew install aglose/apksim/apksim` で導入し、`apksim app-debug.apk` でAPKを起動します。起動前の互換性確認は `apksim compat app-debug.apk`（Python 3が必要）、計装テストは `apksim --instrument app-debug-androidTest.apk app-debug.apk` とREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
