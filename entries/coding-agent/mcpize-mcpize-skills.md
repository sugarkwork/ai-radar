---
name: "MCPize Skills"
genre: "coding-agent"
url: "https://github.com/mcpize/mcpize-skills"
license: "unknown"
flags: ["unverified"]
risk_notes: "Hosted Eventsには対象となる有料ホスティングプランが必要。利用料金の詳細は添付READMEでは不明。 GitHub APIでライセンスを確認できていません。"
repo: "mcpize/mcpize-skills"
stars: 31
forks: 8
open_issues: 3
size_kb: 120
language: "JavaScript"
created: "2026-03-17"
updated: "2026-12-19"
archived: false
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:47:09.803258+00:00"
---

# MCPize Skills

## 出来ること

- idea はワークフロー、データ源、競合、価格の仮定を検討して概要を保存する。build は MCP サーバーの作成・拡張とツール、認可、配信のテストを支援する。publish はデプロイ先とリリースを確認し、掲載内容をレビューして告知資料の下書きを作成する。

## 目的・背景

- MCP サーバーのアイデア検討からテスト済みプロジェクトの作成、必要に応じたマーケットプレイス掲載準備までをエージェントのスキルで支援する。

## 依存関係

- Claude Code ではプラグインとして導入できる。手動導入では対応エージェントのスキルディレクトリを使用し、references ディレクトリを各 SKILL.md の隣に保持する。mcpize dev --events によるローカル検出には CLI 1.4 以降が必要。

## 実行条件

- チェックアウトの検証には Node.js 22 以降を使用する。Claude プラグインの検証には Claude Code が必要。Hosted Events には対象となる有料ホスティングプランが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code で /plugin marketplace add mcpize/mcpize-skills を実行し、続いて /plugin install mcpize@mcpize-skills を実行する。プラグインを再読み込みするかセッションを再起動する。/mcpize:idea で検討を開始し、必要に応じて /mcpize:build を使用する。チェックアウトの検証には npm test を実行する。

## 変更履歴

- 2026-12-22: 初回登録
