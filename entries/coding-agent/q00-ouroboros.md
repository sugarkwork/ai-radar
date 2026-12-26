---
name: "Ouroboros"
genre: "coding-agent"
url: "https://github.com/Q00/ouroboros"
repo: "Q00/ouroboros"
license: "MIT"
stars: 6460
language: "Python"
created: "2026-01-14"
updated: "2026-12-25"
forks: 631
open_issues: 168
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 100
size_kb: 90282
archived: false
flags: ["unverified"]
risk_notes: "READMEはCodex CLIの利用にWSL 2が必要とし、ネイティブWindowsは実験的と説明しています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132168172535238704"]
fetched_at: "2026-12-26T22:59:35.820479+00:00"
---

# Ouroboros

## 出来ること

- ユーザーへの質問で目的を明確にし、確認可能な受け入れ条件を含む仕様（Seed）を作成して、利用中のコーディングエージェントに実装を依頼し、結果を仕様と照合する。READMEにはConsole Chat、CLIコマンド、共有MCPサーバーが案内されています。

## 目的・背景

- 仕様を先に定め、実装後に条件との照合を行うことで、コーディングエージェントが要求に沿ったものを作るための仕組みとして紹介されています。これはREADMEに記載されたプロジェクトの説明です。

## 依存関係

- READMEにあるpip/uv/pipx経由の導入例はPython 3.12以上で、`ouroboros-ai[mcp,tui]`を指定しています。Contributor向け手順ではPython 3.13とuvを使用します。

## 実行条件

- READMEはmacOS、Linux、WSL 2向けのインストーラーを案内し、ネイティブWindowsは実験的、Codex CLIはWSL 2が必要としています。連携対象としてClaude Code、Codex CLI、GitHub Copilot CLI、OpenCode、Hermes、Gemini CLIなどを列挙しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのpip/uv/pipx例では `pip install 'ouroboros-ai[mcp,tui]'` の後に `ouroboros setup --runtime claude-cli` を実行します。基本操作例は `ooo interview "a todo CLI with due dates"`、または仕様作成から実行・照合まで行う `ooo auto "a todo CLI with due dates"` です。

## 変更履歴

- 2026-12-26: 初回登録
