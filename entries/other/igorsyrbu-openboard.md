---
name: "OpenBoard"
genre: "other"
url: "https://github.com/igorsyrbu/openboard"
repo: "igorsyrbu/openboard"
license: "MIT"
stars: 2448
language: "Rust"
created: "2026-12-04"
updated: "2027-01-01"
forks: 368
open_issues: 86
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16540
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・対応条件を整理したもので、独立した実機検証は行っていない。macOS版は未notarizedとREADMEに記載。コネクターはOpenBoard本体の開発元ではなく各作者が保守するものも含まれ、実行にはユーザーアカウントの権限を使う。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xGky/status/2139036429447774218"]
fetched_at: "2027-01-02T09:33:08.932038+00:00"
---

# OpenBoard

## 出来ること

- 個人向けのネイティブなプロジェクト管理アプリ。カンバンまたはリスト表示、項目の種類・優先度・ラベル・期限・モジュール・メモ、変更履歴、添付ファイル、アーカイブに対応。プロジェクトごとの概要表示やテーマ設定、全プロジェクト横断検索もある。データはローカルのSQLiteファイルに保存され、添付ファイルもローカルに置かれる。ボードまたはプロジェクト単位のJSON書き出し、JSONの取り込み、日次バックアップに対応する。ローカル作業ツリーをプロジェクトに関連付けてタスクにGitコミットIDを記録できる。`openboard`コマンドとMCPサーバーから項目の参照・追加・編集・移動・アーカイブ、時間記録、項目のclaimを行えるとREADMEに記載。

## 目的・背景

- READMEでは、アカウント・クラウド・座席課金なしで使える、一人向けのプロジェクト管理アプリとして説明されている。ローカル保存を基本とし、AIエージェントとの協業にも対応する構成。

## 依存関係

- 配布アプリの依存関係は、READMEに記載された範囲ではOSごとに異なる。Windows配布アーカイブには.NETおよびWindows App SDKランタイムが含まれ、別途の再頒布可能パッケージは不要とされる。macOSでソースからビルドする場合はXcode Command Line ToolsとRust 1.91以降が必要。Linux版のソースビルド依存関係は、提示されたREADME本文では確認できない。

## 実行条件

- macOS、Windows、Linux向けの配布物が案内されている。Windowsは10 version 2004以降（Mica利用時はWindows 11）が必要。macOSのソースビルド要件はmacOS 15以降、Xcode Command Line Tools、Rust 1.91以降。WindowsのMCPクライアント接続では配布物内の`bin\openboard.exe`をコマンドに指定し、`mcp`を引数にする。WSLからはWindows版実行ファイルを使う手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsはReleasesからx64またはARM64のZIPを取得して展開し、`OpenBoard.exe`を起動する。macOSは最新DMGを開いてOpenBoardをApplicationsへ移動する。LinuxはREADME記載のx86_64 tar.gz配布物を利用する。初回のmacOS起動では未notarizedのため、READMEはSystem Settings › Privacy & Securityから「Open Anyway」を選ぶ手順を案内している。MCP接続はWindowsでは`bin\openboard.exe mcp`をクライアントに設定し、macOS/LinuxはREADMEのAgents案内を参照する。

## 変更履歴

- 2027-01-02: 初回登録
