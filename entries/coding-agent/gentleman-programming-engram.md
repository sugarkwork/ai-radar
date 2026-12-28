---
name: "Engram"
genre: "coding-agent"
url: "https://github.com/Gentleman-Programming/engram"
repo: "Gentleman-Programming/engram"
license: "MIT"
stars: 8717
language: "Go"
created: "2026-02-16"
updated: "2026-12-28"
forks: 861
open_issues: 107
commits_30d: 48
commit_cadence: "daily"
commits_90d: 100
size_kb: 40384
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は「any coding agent」と述べるが、READMEが明示するのはMCP互換エージェント。READMEに列挙された14のセットアップ対象とMCP互換性の範囲に表現を限定する。 README添付文面にはQuickstartの具体的なコマンドが含まれていないため、導入コマンドと完全な最短手順は確認できていない。投稿の「any coding agent」は公式READMEの明示範囲（MCP互換エージェント）より広い表現。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RoundtableSpace/status/2130554286132404559"]
fetched_at: "2026-12-28T23:19:31.843754+00:00"
---

# Engram

## 出来ること

- AIコーディングエージェント向けに永続メモリを提供する。READMEでは、エージェントがMCP stdio経由でEngramに接続し、SQLite + FTS5のデータベースを使う構成を説明している。CLI、HTTP API、MCP、対話型TUIから利用でき、Claude Code、OpenCode、Gemini CLI、Codex、VS Code (Copilot)、Antigravity、Cursor、Windsurfなどに対応するとREADMEに記載。

## 目的・背景

- READMEは、コーディングエージェントがセッション終了後に情報を忘れる課題に対し、永続メモリを提供するプロジェクトとして紹介している。

## 依存関係

- READMEの説明ではGo製の単一バイナリで、SQLite + FTS5を利用する。Node.js、Python、Dockerは不要とされている。

## 実行条件

- READMEにはmacOS、Linux、Windows対応と記載。データディレクトリの既定値は ~/.engram で、ENGRAM_DATA_DIR を設定する場合は空でない絶対パスが必要。WindowsではローカルSQLiteを使う一部コマンドの起動時にデータディレクトリ内の一時フォルダを作成・確認し、利用できない場合は診断付きで起動に失敗すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付されたREADME範囲にはQuickstartへのリンクはあるが、具体的な導入・起動コマンドは含まれていないため、ここでは手順を記載しない。

## 変更履歴

- 2026-12-28: 初回登録
