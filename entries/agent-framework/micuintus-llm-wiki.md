---
name: "llm-wiki"
genre: "agent-framework"
url: "https://github.com/micuintus/llm-wiki"
repo: "micuintus/llm-wiki"
license: "MIT"
stars: 38
language: "unknown"
created: "2026-04-29"
updated: "2026-10-26"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 120
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135836844306866335"]
fetched_at: "2026-12-24T05:31:39.898233+00:00"
---

# llm-wiki

## 出来ること

- READMEによると、LLMエージェントがMarkdownのWikiを整理し、要約、相互リンク、矛盾の指摘を行うためのスキル。Pi、Claude Code、opencode、Gemini CLIなどのセッション記録を扱うレシピや、コードを行番号付きで検索・引用するレシピを含む。Webチャット取り込みは別パッケージとして案内されている。

## 目的・背景

- 作者は、知識を生の資料から毎回再構成する代わりに、利用者が資料を選び、LLMが整理を担うことで知識を積み上げるパターンを目指すと説明している。WikiはプレーンなMarkdownファイルで、エージェントやスキルを切り替えてもデータを持ち運べるとしている。これらはREADMEに記された設計意図・説明で、独立した効果測定ではない。

## 依存関係

- READMEは「No dependencies, no CLI, no web server, no Obsidian plugin」と説明している。PiではnpmまたはGitHub経由でインストールでき、その他のエージェント向けにはスキルディレクトリのコピー手順が記載されている。

## 実行条件

- READMEに掲載された一般向け手順は、GitHubのmainブランチのtar.gzをcurlで取得し、tarで展開してエージェントのskillsディレクトリへ配置する方法。Piでは `pi install npm:@micuintus/llm-wiki` または `pi install git:github.com/micuintus/llm-wiki` を案内している。各エージェントの対応バージョンやOS別条件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piの場合は `pi install npm:@micuintus/llm-wiki` を実行する。その他のエージェントでは、README掲載のcurl/tarコマンドでスキルディレクトリを配置する。READMEは `SKILL.md` を常時読み込むファイル、`references/` 内のレシピを必要時に読むファイルとして説明している。

## 変更履歴

- 2026-12-24: 初回登録
