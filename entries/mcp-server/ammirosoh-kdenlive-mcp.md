---
name: "Kdenlive MCP"
genre: "mcp-server"
url: "https://github.com/AMMIROSOH/Kdenlive-mcp"
flags: ["unverified"]
risk_notes: "公開プレビュー版。ローカルAI解析は未実装。元投稿のFable 5.2を中心とする構成と本リポジトリの連携はREADMEでは確認できない。"
repo: "AMMIROSOH/Kdenlive-mcp"
stars: 25
forks: 1
open_issues: 4
size_kb: 304
language: "TypeScript"
created: "2026-06-21"
updated: "2026-09-21"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/FelpsCrypto/status/2120642379007057978"]
fetched_at: "2026-12-20T21:39:08.350905+00:00"
---

# Kdenlive MCP

## 出来ること

- MCP経由でタイムライン編集、字幕・エフェクト・遷移の操作、プレビューと書き出しを管理する。出力の音声同期、音量、黒画面、静止画面などを検査する。Kdenlive 26.04.xおよびOTIO 0.18.1への編集可能なエクスポートを説明している。ローカルAI解析は予定段階。

## 目的・背景

- バージョン管理されたJSONプロジェクトを正本とし、リビジョンを確認して編集を適用する。MLTへの変換とレンダリングをローカル環境で行う設計。

## 依存関係

- Node.js 22以上、pnpm 9、Kdenliveまたは個別のMLT・FFmpegが必要。動画処理用バイナリは同梱されない。

## 実行条件

- READMEにはPowerShellとLinuxの導入手順がある。MCP接続はstdioまたは認証付きループバックHTTP。アクセス先のルートディレクトリを指定する。リポジトリはApache-2.0で、外部ツールにはそれぞれのライセンスが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PowerShellでは `git clone https://github.com/AMMIROSOH/Kdenlive-mcp.git`、`cd Kdenlive-mcp`、`Set-ExecutionPolicy -Scope Process Bypass`、`.\scripts\install.ps1 -AddToPath`、`kdenlive-mcp --doctor` の順に実行する。MCPクライアントに `kdenlive-mcp --root /path/to/video-workspace --client-id my-mcp-client` を登録し、rootには絶対パスを指定する。Linuxでは `./scripts/install.sh` を使用する。

## 変更履歴

- 2026-12-20: 初回登録
