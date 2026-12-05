---
name: "Taskmaster"
genre: "coding-agent"
url: "https://github.com/eyaltoledano/claude-task-master"
repo: "eyaltoledano/claude-task-master"
license: "unknown"
stars: 28521
language: "JavaScript"
created: "2025-03-04"
updated: "2026-04-28"
forks: 2631
open_issues: 214
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 29288
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジはMIT with Commons Clauseを示す一方、取得済みGitHub APIのlicense値はunknown。ライセンス条件は一次資料で確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:38:02.758474+00:00"
---

# Taskmaster

> 出典の確認日時: 2026-11-22 13:37 UTC ～ 2026-11-22 13:38 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- AIを使った開発タスク管理システムとして、複数のAIプロバイダーを利用するタスク関連コマンドを提供するとREADMEで説明されています。詳細な機能はREADME記載の公式ドキュメントを参照してください。

## 目的・背景

- ClaudeやCursor AIなどのAIチャットと連携する開発向けタスク管理システムとして紹介されています。

## 依存関係

- AIを使うコマンドには対応プロバイダーのAPIキーが必要です。READMEではAnthropic、OpenAI、Google Gemini、Perplexity、xAI、OpenRouterのキー、またはClaude Code CLI／Codex CLIのOAuth利用を挙げています。調査モデルは任意です。

## 実行条件

- README記載のMCP設定ではNode.jsパッケージ `task-master-ai` を `npx -y task-master-ai` で起動します。少なくとも1つの対応APIキーが必要ですが、Claude CodeまたはCodex CLIをOAuthで使う場合はAPIキー不要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- エディタのMCP設定に `task-master-ai` サーバーを追加し、`command` を `npx`、`args` を `["-y", "task-master-ai"]` に設定します。利用するプロバイダーのAPIキーを環境変数に設定してください。Claude Code CLIでは `claude mcp add taskmaster-ai -- npx -y task-master-ai` を実行する手順もREADMEにあります。

## 変更履歴

- 2026-12-05: 初回登録
