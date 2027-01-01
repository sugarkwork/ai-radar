---
name: "AI Handoff"
genre: "coding-agent"
url: "https://github.com/CloudCorpRecords/ai-handoff"
flags: ["unverified"]
risk_notes: "ライセンスは取得済みのリポジトリ情報で unknown。利用・改変・再配布の条件は確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "CloudCorpRecords/ai-handoff"
stars: 0
forks: 0
open_issues: 0
size_kb: 20
language: "Python"
created: "2026-10-27"
updated: "2026-10-27"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138923186586525788"]
fetched_at: "2027-01-01T10:34:56.609820+00:00"
---

# AI Handoff

## 出来ること

- リポジトリ内の docs/AI_HANDOFF.md を共有ファイルとして、AIコーディングツール間で作業内容や質問を引き継ぐ。READMEには handoff_read、handoff_append、handoff_ask、handoff_answer、handoff_status のMCPツール、Muse向けの ai-handoff スキルと handoff-read / handoff-write / handoff-ask コマンドが記載されている。

## 目的・背景

- 人がAIツール間の情報を手作業で翻訳する負担を減らす目的で、リポジトリごとの共有ファイルを使う。READMEでは、引き継ぎ内容は追記型で、確認済みの扱いにはコマンドと観測結果が必要と説明されている。

## 依存関係

- MCPサーバーは Python で起動する。READMEはサーバーをstdlib-onlyに保つ方針を記載している。Claudeを起動する ping-claude.sh の利用には、Claude Codeへの ai-handoff MCPサーバー登録が必要。

## 実行条件

- エージェントをGitリポジトリ内で起動するか、repo引数または AI_HANDOFF_REPO を指定する。Gitリポジトリ外ではhookは何もせず、MCPツールはエラーを返すとREADMEにある。Claude Codeを起動する手順にはClaude CodeとMCPサーバーのユーザースコープ登録が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、GitHubからリポジトリを取得し、取得したチェックアウトからMuseプラグインをインストールする流れ。例: `git clone https://github.com/CloudCorpRecords/ai-handoff.git`、続けて `muse plugins install /path/to/ai-handoff`。相手側のClaudeを起動する場合は、README記載の `claude mcp add -s user ai-handoff -- python3 /path/to/ai-handoff/mcp/server.py` でMCPサーバーを登録する。

## 変更履歴

- 2027-01-01: 初回登録
