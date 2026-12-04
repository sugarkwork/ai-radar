---
name: "Antigravity Skill Vault"
genre: "coding-agent"
url: "https://github.com/rmyndharis/antigravity-skills"
repo: "rmyndharis/antigravity-skills"
license: "MIT"
stars: 2192
language: "JavaScript"
created: "2026-01-17"
updated: "2026-12-02"
forks: 309
open_issues: 1
commits_30d: 26
commit_cadence: "daily"
commits_90d: 34
size_kb: 2651
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/omnisc1entt/status/2128276974661468606"]
fetched_at: "2026-12-03T01:16:55.213571+00:00"
---

# Antigravity Skill Vault

## 出来ること

- Google Antigravity向けに、技術プレイブック、専門エージェント、複数段階の手順を含む307個のAgent Skillsを提供する。npm CLIでスキルを検索し、名前・タグ・キュレーション済みバンドルを指定して導入できる。

## 目的・背景

- READMEによると、導入済みスキルのメタデータはセッション開始時に読み込まれるため、必要なスキルを選んで導入し、無関係な自動有効化やコンテキスト使用を抑えることを意図している。

## 依存関係

- CLIの利用にはNode.js 22以上とnpmが必要。READMEではリポジトリのcloneは任意としている。

## 実行条件

- CLIはnpxまたはグローバルインストールしたag-skillsから実行する。スキルの導入先はworkspaceが標準で、--globalまたはAG_SKILLS_DIRでグローバル導入先を指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx @rmyndharis/antigravity-skills search kubernetes`で検索する。2. `npx @rmyndharis/antigravity-skills install bash-pro`で単一スキルを導入する。3. または`npx @rmyndharis/antigravity-skills install --bundle core-dev`でバンドルを導入する。

## 変更履歴

- 2026-12-04: 初回登録
