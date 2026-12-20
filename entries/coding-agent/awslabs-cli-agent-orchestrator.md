---
name: "CLI Agent Orchestrator (CAO)"
genre: "coding-agent"
url: "https://github.com/awslabs/cli-agent-orchestrator"
repo: "awslabs/cli-agent-orchestrator"
license: "Apache-2.0"
stars: 1996
language: "Python"
created: "2025-07-29"
updated: "2026-12-20"
forks: 412
open_issues: 258
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 66913
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/hsianghui/status/2134629888913268952"]
fetched_at: "2026-12-20T23:10:55.939184+00:00"
---

# CLI Agent Orchestrator (CAO)

## 出来ること

- 公式READMEによると、CAOは複数のAIコーディングCLIを調整し、supervisorが専門エージェントへ並列または順次に作業を委任できるようにします。ローカルのcao-serverがprovider CLIを分離された端末セッションで起動し、エージェントは各CLI本来のプロセス、認証、機能を保ちます。Web UIとMCPを含む操作面も案内されています。

## 目的・背景

- 複数のコーディングCLIをsupervisorとworkerとして連携させ、作業を分担・調整するためのツールです。

## 依存関係

- README記載の前提条件はPython 3.11以降、tmux 3.3以降、uv、および対応provider CLIのうち少なくとも1つです。provider CLIはCAO起動前にインストールして認証しておく必要があります。READMEにはKiro CLI、Claude Code、Codex CLI、Antigravity CLI、Hermes、Kimi CLI、Qwen Code、MiniMax Code、Mistral Vibe、GitHub Copilot CLI、OpenCode CLI、Oh My Pi (OMP) CLI、Cursor CLI、Grok Build CLIが挙げられています。

## 実行条件

- READMEはローカルのcao-serverを起動して稼働させたままにし、別ターミナルで作業対象のプロジェクトディレクトリに移動してsupervisorを起動する手順を示しています。無指定時のproviderはKiro CLIです。別providerを使う場合は各provider向けガイドにあるprovider overrideを使うよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `cao install code_supervisor` を実行します。
2. ターミナルAで `cao-server` を起動し、そのまま稼働させます。
3. ターミナルBで対象プロジェクトへ移動し、`cao launch --agents code_supervisor` を実行します。
4. 起動ターミナル、README記載のWeb UI案内、またはtmux sessionからsupervisorを確認します。
5. 終了時は `cao shutdown --session {session-name}` を実行します。全CAO sessionを止める場合は `cao shutdown --all` を使います。

## 変更履歴

- 2026-12-20: 初回登録
