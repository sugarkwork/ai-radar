---
name: "GeminiAgent"
genre: "mcp-server"
url: "https://github.com/judygirlsuper/GeminiAgent"
repo: "judygirlsuper/GeminiAgent"
license: "MIT"
stars: 2
language: "Python"
created: "2026-12-15"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 1011
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・安全性の説明は作者による記述で、独立した実機検証は確認していません。Gemini.appのサインイン、Task Mode、ローカルフォルダアクセス、およびmacOSアクセシビリティ権限が必要です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136018492155670779"]
fetched_at: "2026-12-24T20:30:32.406476+00:00"
---

# GeminiAgent

## 出来ること

- READMEによると、GeminiAgentはmacOSネイティブのGemini.app（Task Mode）をローカルのバックグラウンドサブエージェントとして扱うMCPサーバーです。非同期タスクの送信・状態確認・結果取得などのツールを公開し、ホスト切断後もデーモンがタスクを管理すると説明されています。Git worktreeによる変更分離とパッチ出力にも対応するとしています。これらはREADME上の作者説明です。

## 目的・背景

- READMEは、Antigravity、Claude Code、Codex、CursorなどのローカルAIホストからGemini.appを利用する用途を掲げています。通信傍受やMITMプロキシを行わず、Gemini.appの認証情報や暗号化メッセージ本文を読まず、同アプリの非公開データベースへ書き込まないと説明しています。一方、特定のローカルメタデータファイルは読み取り専用で参照すると記載されています。

## 依存関係

- README記載の前提はmacOS、Xcode Command Line Tools（`swiftc`）、システムPython 3.9以上です。第三者Python依存はないとREADMEに記載されています。Gemini.appがインストール済みで、サインイン、Task Mode、ローカルフォルダアクセスが有効であることも必要です。

## 実行条件

- READMEのセットアップ手順では、Gemini.appのメインウィンドウをバックグラウンドで開き、サイドバーを表示した状態にし、macOSのアクセシビリティ設定で実行元のターミナルまたはホストアプリに権限を付与します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、公式リポジトリをcloneし、`bash scripts/build_native.sh`でSwift補助プログラムをビルド、`./bin/gemini-agent-ax self-test`を実行する流れです。その後、Gemini.appで作業フォルダを許可し、アクセシビリティ権限を設定して、`python3 -m gemini_agent.cli doctor --json`で診断します。MCPホスト登録には`python3 -m gemini_agent.cli setup-agent`を使用します。

## 変更履歴

- 2026-12-24: 初回登録
