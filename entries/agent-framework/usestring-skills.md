---
name: "String Web Access skills"
genre: "agent-framework"
url: "https://github.com/usestring/skills"
repo: "usestring/skills"
license: "MIT"
stars: 14
language: "Python"
created: "2026-10-05"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 15
size_kb: 76
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:35:34.043015+00:00"
---

# String Web Access skills

## 出来ること

- String Web Access向けのAgent Skillsを提供するリポジトリ。READMEでは、Web検索、任意URLの取得、サイト内URLの列挙、取得結果のMarkdown化を用途として説明している。

## 目的・背景

- 複数段階のWeb作業で検索・取得・ブラウザー利用を使い分けるためのSkill群。READMEはこのリポジトリをStringのskillsの正本とし、Claude Code、Cursor、Gemini CLI、Grok向けリポジトリには同期されたコピーを置くと説明している。

## 依存関係

- string-cli SkillはString CLIが必要。string fetchとstring searchはキーなしで使えるとREADMEに記載されているが、その他のコマンドはString API keyが必要。ほかのSkillはString Web AccessのMCPツールを利用し、ホストMCPサーバーへの接続とString API keyが必要。

## 実行条件

- Skill対応エージェントで利用できるとREADMEに記載。Muse CodeではGit clone後にmuse skills installを実行する手順が示されている。ChatGPT/Codex向けはString plugin、Codex CLIでは/pluginsからの導入手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Skill対応エージェントでは `npx skills add usestring/skills` を実行する。単一Skillだけ導入する場合は `npx skills add usestring/skills --skill string-web-access` のように `--skill` を指定する。

## 変更履歴

- 2026-12-28: 初回登録
