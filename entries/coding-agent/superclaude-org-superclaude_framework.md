---
name: "SuperClaude Framework"
genre: "coding-agent"
url: "https://github.com/SuperClaude-Org/SuperClaude_Framework"
repo: "SuperClaude-Org/SuperClaude_Framework"
license: "MIT"
stars: 24035
language: "Python"
created: "2025-06-22"
updated: "2026-12-18"
forks: 1978
open_issues: 78
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 6
size_kb: 4650
archived: false
flags: ["unverified"]
risk_notes: "READMEは任意のMCP導入で「2–3x faster」「30–50% fewer tokens」と主張していますが、独立した測定条件や検証結果は添付資料から確認できません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136423711637160032"]
fetched_at: "2026-12-25T23:22:21.292996+00:00"
---

# SuperClaude Framework

## 出来ること

- READMEによると、Claude Codeにslash command、専門エージェント、behavior mode、MCP連携を提供する。v4.3.1は30個のslash commandを案内し、例として `/sc:research`、`/sc:implement`、`/sc:test` を挙げている。

## 目的・背景

- Claude Codeを、開発ライフサイクルに沿った構造化された開発環境にするためのmeta-programming configuration frameworkとして説明されている。Anthropicとの提携・公認関係はないとREADMEに記載。

## 依存関係

- 基本機能の導入例はpipx経由の `superclaude` またはGitからのインストール。MCPサーバーは任意で、READMEはTavilyやContext7などを例示している。個々のMCPの追加条件はこのREADME抜粋だけでは確認できない。

## 実行条件

- README記載の現行安定版はv4.3.1で、Claude Codeの再起動後にslash commandを利用する手順。pipx経由では `pipx install superclaude`、続けて `superclaude install` を実行する。OS別の要件やPythonのバージョン条件は添付README抜粋に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pipx install superclaude` を実行。 2. `superclaude install` でcommandsを導入。 3. Claude Codeを再起動し、`/sc` または `/sc:implement` などを使う。必要に応じて `superclaude mcp --list` でMCP候補を確認し、任意のMCPを導入する。

## 変更履歴

- 2026-12-25: 初回登録
