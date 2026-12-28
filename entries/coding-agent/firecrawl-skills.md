---
name: "Firecrawl Skills"
genre: "coding-agent"
url: "https://github.com/firecrawl/skills"
repo: "firecrawl/skills"
license: "ISC"
stars: 214
language: "unknown"
created: "2026-04-08"
updated: "2026-12-28"
forks: 43
open_issues: 7
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 42
size_kb: 594
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2130873591017427233"]
fetched_at: "2026-12-28T08:36:23.666371+00:00"
---

# Firecrawl Skills

## 出来ること

- Firecrawl CLIを使ったWeb検索・ページ取得・クロール・操作などをエージェントに案内するCore Skills、Firecrawl APIを製品コードへ統合するBuild Skills、リード獲得や調査などの作業レシピ、AlexandriaのデータワークフローSkillsを配布する。Claude Code、Cursor、OpenAI Codex向けプラグインとしても利用できる。これらはREADMEの説明であり、個々の機能の実行結果を独立に確認したものではない。

## 目的・背景

- このリポジトリは配布カタログで、`skills/`以下の各ディレクトリはCI同期されたミラー。変更の投稿先はカテゴリごとのソースリポジトリ等とREADMEに記載されている。

## 依存関係

- READMEの前提条件はFirecrawlアカウントまたはセルフホスト環境。クラウド利用では`FIRECRAWL_API_KEY`が必要。CLI経由の利用にはFirecrawl CLI、MCP利用には対応エディターとAPIキー設定が関係する。

## 実行条件

- READMEには`npx skills add firecrawl/skills`によるインストール手順がある。特定Skillは`--skill`で指定できる。CLIの初期設定には`npx -y firecrawl-cli@latest init`も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は`npx skills add firecrawl/skills`。特定のSkillだけを選ぶ場合は`npx skills add firecrawl/skills --skill firecrawl-build`のように指定する。

## 変更履歴

- 2026-12-28: 初回登録
