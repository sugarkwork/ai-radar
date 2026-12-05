---
name: "EAC-Desktop"
genre: "coding-agent"
url: "https://github.com/Ebony-Vinyl/EAC-Desktop"
repo: "Ebony-Vinyl/EAC-Desktop"
license: "MIT"
stars: 3755
language: "JavaScript"
created: "2026-08-14"
updated: "2026-11-22"
forks: 98
open_issues: 25
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 306805
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2119596210872873172"]
fetched_at: "2026-11-22T15:59:48.747658+00:00"
---

# EAC-Desktop

> 出典の確認日時: 2026-11-22 15:59 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- DeepSeek Harnessを基盤とするデスクトップ作業環境。対話、プロジェクトファイル、ツール実行、プラグインを連携し、作業ディレクトリでのタスク実行、会話中のファイル変更確認・復元、長い対話のコンテキスト管理、プラグインの管理、環境ごとのデータ分離などを提供するとREADMEは説明している。モデル呼び出しには利用者が設定したプロバイダーを使う。

## 目的・背景

- READMEは、デスクトップ体験、実行サービス、HarnessのAgentカーネル、拡張パッケージの役割を分けた構成を説明している。OS統合やウィンドウ機能を担うTauri、実行環境やプロセスを管理するNode sidecar、Agent実行や会話を担うHarnessの三層を掲げる。

## 依存関係

- READMEのソース開発手順では、Git、Node.js 24、pnpm 11.7.0、Rust stableを使用する。Harnessカーネルは固定されたローカルvendor工件を取得してから依存関係をインストールする。WindowsではRustターゲット用C++構築ツール、LinuxではTauri/WebKitGTK依存が必要とされる。

## 実行条件

- READMEによると、通常利用ではNode.jsを別途インストールせずに使えるよう、Node.js、npm、dsh実行リソースを同梱する。配布版はWindows x64 v6.0.0、Linux x64 v5.3.6、macOS arm64 v5.1.0を掲載。掲載バージョンと更新日はREADME記載時点のもの。モデル呼び出しには設定済みプロバイダーが必要。DPXは既定パスと環境変数を管理するが、ファイルシステムのサンドボックス隔離は提供しないとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 通常利用はREADMEの「ダウンロードと起動」から利用環境に合うReleaseパッケージを取得して起動する。配布ファイルの確認手順として、PowerShellで `Get-FileHash -LiteralPath '<ダウンロードファイルのパス>' -Algorithm SHA256` を実行し、同じReleaseのチェックサム一覧と照合する方法が記載されている。

## 変更履歴

- 2026-12-05: 初回登録
