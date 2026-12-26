---
name: "D1V"
genre: "coding-agent"
url: "https://github.com/d1vai/d1v-app"
repo: "d1vai/d1v-app"
license: "MIT"
stars: 10
language: "Swift"
created: "2025-11-19"
updated: "2026-12-26"
forks: 1
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 43378
archived: false
flags: ["unverified"]
risk_notes: "Windows版は未署名のプレビューで、READMEによると後半3エージェント、クラウドページ、サインインが未対応またはプレースホルダー。READMEの性能値は作者記載であり、メモリ比較は同条件ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136813193037328548"]
fetched_at: "2026-12-26T15:47:36.316861+00:00"
---

# D1V

## 出来ること

- macOSとWindowsで、PCにインストール済みのClaude Code、Codex、GitHub Copilot、Google Antigravity、CodeBuddy/WorkBuddy、OpenCode、DeepSeek Harness、MiniMax Code、ZCodeを利用できる。サイドバーに対応エージェントの使用量を表示し、会話の途中で別エージェントやモデルへ切り替えられる。APIキーによるOpenAIまたはAnthropic API互換サービス、およびOllamaやLM Studioなどのローカルサーバーも選択肢としてREADMEに記載。セッションはアプリを閉じた後もRustデーモン d1vd で継続する。

## 目的・背景

- 複数のコーディングエージェントを一つのネイティブアプリで扱い、共通の画面から会話、承認、変更、ファイル、ターミナル、バックグラウンドタスクを管理する。READMEは使用量の確認と、会話中のエージェント／モデル切替も機能として説明している。

## 依存関係

- ソースからビルドする場合、macOSはXcode、XcodeGen、Rust 1.95以降と隣接配置した d1v-cli が必要。Windowsは.NET 9 SDK、MSVCツールチェーン付きRust、隣接配置した d1v-cli が必要。iOS/iPadOSはXcodeGen生成後にXcodeでビルド。AndroidはJDK 17とAndroid SDK platform 35が必要。利用時は各エージェントのアカウントが必要で、独自APIキーまたはローカルサーバーも利用可能とREADMEに記載。

## 実行条件

- README記載の条件：macOS 14以降（Apple silicon／Intel）、Windows 10 2004以降（x64／ARM64、未署名プレビュー）。iOS/iPadOS 17以降はクラウドプロジェクト用でローカルセッション非対応。Android 8.0以降はクラウドプロジェクトとペアリングしたPC向けで、ローカルセッション非対応。Linuxにはデスクトップアプリがなく、ターミナルでd1v-cliを使う案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのMac向けソースビルド手順：d1v-cliを本リポジトリの隣に置き、d1v-cliで `cargo build -p d1v-daemon --bin d1vd` を実行。続いて `apple/` で `xcodegen generate` を実行し、README記載の設定を付けて `xcodebuild` でD1Vスキームをビルドする。最後に `D1V_DAEMON_BIN` を生成した `d1vd` に設定してアプリ実行。Windows、iOS、Androidのビルド手順もREADMEに掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
