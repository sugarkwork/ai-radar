---
name: "OpenWiki"
genre: "coding-agent"
url: "https://github.com/langchain-ai/openwiki"
repo: "langchain-ai/openwiki"
license: "MIT"
stars: 18469
language: "TypeScript"
created: "2026-06-22"
updated: "2026-12-25"
forks: 1364
open_issues: 275
commits_30d: 55
commit_cadence: "daily"
commits_90d: 100
size_kb: 39386
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2123790971087499585"]
fetched_at: "2026-12-26T02:32:39.200527+00:00"
---

# OpenWiki

## 出来ること

- コードベースと知識ソースを、利用者が所有するリンク付きMarkdown wikiにまとめるリポジトリです。READMEでは、ソースの根拠を追跡して変更された内容に応じた更新を行い、コーディングエージェントから質問・検索に使えるほか、CLIによるリポジトリ文書の作成、個人知識、定期更新にも対応すると説明されています。

## 目的・背景

- コードと文書のずれを減らし、エージェントがリポジトリの構造や関連情報を参照しやすくするためのwiki作成・更新ツールです。機能説明は公式READMEの記載で、独立した効果測定は確認していません。

## 依存関係

- README記載の導入方法は `npm install -g openwiki` です。コーディングエージェント連携では、そのエージェントの認証済みモデルセッションとリポジトリ用ツールを利用し、別途モデルプロバイダーを設定しないと説明されています。

## 実行条件

- READMEではNode.js 22.22.0以上が必要とされています。対応エージェントにはCodex、Claude Code、OpenCode、Cursor、IBM Bob / Bob Shell、Kiro、Oh My Pi、Antigravity、GitHub Copilot CLI、Piが掲載されています。WindowsではNode.jsのパッケージマネージャーでの導入を案内し、Bun利用時に `better-sqlite3` のビルドへ移行する場合はVisual Studio Build ToolsのC++ワークロードが必要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.22.0以上の環境で `npm install -g openwiki` を実行します。Piの場合は `pi install npm:openwiki` を使います。2. 利用するエージェントに応じて、README記載の `openwiki integrations install <agent>` コマンドで連携を設定します。3. エージェントで対象リポジトリを開き、「Initialize this repository's OpenWiki from the current source and tests.」と依頼します。生成先は既定で `openwiki/` です。

## 変更履歴

- 2026-12-26: 初回登録
