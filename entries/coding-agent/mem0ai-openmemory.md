---
name: "OpenMemory"
genre: "coding-agent"
url: "https://github.com/mem0ai/openmemory"
flags: ["unverified"]
risk_notes: "READMEではautosyncは「coming soon」とされ、READMEに記載された利用可能なハーネスはClaude Code、Codex、OpenCodeです。セットアップ要件や依存関係はREADMEから確認できません。"
repo: "mem0ai/openmemory"
stars: 116
forks: 13
open_issues: 2
size_kb: 8838
language: "TypeScript"
created: "2026-07-06"
updated: "2026-07-29"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ruyi3699/status/2124424646389018730"]
fetched_at: "2026-12-26T23:17:41.172976+00:00"
---

# OpenMemory

## 出来ること

- 公式READMEによると、Claude Code、Codex、OpenCode間でコーディングセッションをインポート・エクスポートできます。ローカルのセッションをプレビューし、移行するものを選べます。READMEではautosyncは「coming soon」と説明されています。

## 目的・背景

- READMEは、コーディングハーネスを切り替える際に以前の会話コンテキストを引き継ぎにくい問題を挙げ、ハーネス間でセッションを移行する用途を説明しています。

## 依存関係

- READMEに依存関係の記載はありません。

## 実行条件

- READMEにはシェル経由のインストールコマンドとTUI・CLIの起動例があります。OS、必要なランタイムや追加の実行条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール例は `curl -fsSL https://raw.githubusercontent.com/mem0ai/openmemory/main/scripts/install.sh | bash` です。対話式ウィザードは `openmemory tui` で起動します。CLIでは `openmemory port --from <src> --to <dest> --all` を使い、`--id <session-id>`、`--force`、`--json` の指定もできます。

## 変更履歴

- 2026-12-26: 初回登録
