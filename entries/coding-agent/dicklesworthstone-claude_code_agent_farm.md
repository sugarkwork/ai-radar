---
name: "Claude Code Agent Farm"
genre: "coding-agent"
url: "https://github.com/Dicklesworthstone/claude_code_agent_farm"
repo: "Dicklesworthstone/claude_code_agent_farm"
license: "unknown"
stars: 925
language: "Shell"
created: "2025-06-28"
updated: "2026-09-21"
forks: 107
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 1044
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIのlicense値はunknown。READMEのバッジは「MIT+OpenAI/Anthropic Rider」と表示しているが、ライセンスの実際の条件はここでは確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:35:07.564561+00:00"
---

# Claude Code Agent Farm

> 出典の確認日時: 2026-11-22 13:34 UTC ～ 2026-11-22 13:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、複数のClaude Codeセッションを並列実行し、バグ修正、ベストプラクティスの実装、複数エージェントによる協調開発を行う。ロックによる競合防止、進捗監視、自動再起動、GitコミットとHTMLレポート、JSON設定に対応すると説明されている。

## 目的・背景

- 大規模なコード改善を複数のAIエージェントに分担させ、並行して進めるためのオーケストレーション用フレームワーク。READMEは最大50エージェントの設定が可能と説明している。

## 依存関係

- README記載の主な前提はPython 3.13以上、tmux、Claude Code、git、uv。対象プロジェクトに応じて bun、mypy、ruffなどのツールも必要になる場合がある。

## 実行条件

- READMEの標準構成ではClaude Codeのインストールと設定、および `cc` エイリアスが必要。別の対話型コーディングCLIも起動できるが、Claude Code固有の監視・コンテキスト管理・ヘルスチェック機能は低下または動作しない場合があるとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`chmod +x setup.sh` の後に `./setup.sh` を実行してセットアップする。その後 `claude-code-agent-farm doctor --path /path/to/project` で事前確認し、対象プロジェクトと設定ファイルを指定して実行する。

## 変更履歴

- 2026-12-05: 初回登録
