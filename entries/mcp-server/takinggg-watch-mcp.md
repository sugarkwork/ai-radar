---
name: "watch-mcp"
genre: "mcp-server"
url: "https://github.com/Takinggg/watch-mcp"
repo: "Takinggg/watch-mcp"
license: "MIT"
stars: 4
language: "Swift"
created: "2026-10-18"
updated: "2026-10-18"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 22
size_kb: 4379
archived: false
flags: ["unverified"]
risk_notes: "文字起こしのlanguage指定例はありますが、対応言語の完全な一覧と日本語対応はREADMEから確認できません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/CY160909/status/2124681589430874131"]
fetched_at: "2026-11-23T12:17:06.187398+00:00"
---

# watch-mcp

> 出典の確認日時: 2026-11-23 12:16 UTC ～ 2026-11-23 12:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、動画ファイルから変化に応じて選んだキーフレームをラベル付きストーリーボードにまとめ、Whisperによるタイムスタンプ付き文字起こしを提供します。`zoom`で短い区間の連続フレームを確認し、`frame`で指定時刻の高解像度静止画や切り抜きを取得できます。MCPツールとして`watch_video`、`zoom`、`frame`、`transcribe`などを公開します。macOS用の画面録画アプリWatchRecorderについても記載があります。

## 目的・背景

- READMEでは、動画・音声を直接扱えないAIに対して、動画をストーリーボード画像とテキストのツール結果に変換して渡す目的を説明しています。ローカル処理でアップロードしないという説明は配布者の記載で、独立には確認していません。

## 依存関係

- README記載の依存要件はNode.js 20以降です。ffmpegとffprobeはパッケージ経由で提供され、Whisperバインディングはビルド済みとされています。初回の文字起こし時にSilero音声検出モデルとWhisperモデルをHugging Faceから取得し、公開SHA-256との照合を行うとの説明があります。

## 実行条件

- Claude Code、Codex、Claude Desktop、CursorへのMCPサーバー登録手順がREADMEにあります。`npx -y watch-mcp install`による一括登録、または各クライアントの設定ファイルを使った手動登録が可能と記載されています。macOSではWatchRecorderアプリをビルドするとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以降の環境で`npx -y watch-mcp install`を実行してMCPサーバーを登録し、AIクライアントから動画ファイルのパスを指定して`watch_video`を利用する手順がREADMEにあります。音声モデルを事前取得する場合は`npx -y watch-mcp setup`を実行します。

## 変更履歴

- 2026-12-05: 初回登録
