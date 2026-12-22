---
name: "Seedance 2.0 Prompt Writing Skills"
genre: "prompt-design"
url: "https://github.com/dexhunter/seedance2-skill"
repo: "dexhunter/seedance2-skill"
license: "MIT"
stars: 4691
language: "unknown"
created: "2026-02-11"
updated: "2026-09-19"
forks: 400
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2059
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:26:26.003823+00:00"
---

# Seedance 2.0 Prompt Writing Skills

## 出来ること

- 公式READMEによると、ByteDanceの動画生成モデルJimeng Seedance 2.0向けに、入力制約、@参照構文、カメラ用語、プロンプト構成パターンを扱い、広告・ドラマ・MV・教育コンテンツなどのテンプレートを提供する。これはプロンプト作成ガイドの説明であり、動画生成の品質や効果を独立に確認したものではない。

## 目的・背景

- Seedance 2.0向けの動画生成プロンプトを作成するためのAgent Skillsとして公開されている。READMEはClaude Code、Cursor、Clineなど互換エージェントで利用できるとしている。

## 依存関係

- READMEはClaude Code、Cursor、Clineなどの互換エージェントを挙げている。skills CLIを使う場合はnpx経由で導入する手順が示されている。

## 実行条件

- README記載の手動導入は、リポジトリを取得し、SKILL.mdを~/.claude/skills/へコピーする方法。英語版と中国語版のファイルが用意されている。別案として npx skills add dexhunter/seedance2-skill が記載されている。

対応言語: READMEにあるスキル資料の言語は英語（SKILL.md）と中国語（zh/SKILL.md）。プロンプト作成機能が受け付ける自然言語の範囲はREADMEでは確認できない。（出典: https://github.com/dexhunter/seedance2-skill）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI手順は `npx skills add dexhunter/seedance2-skill`。手動の場合はリポジトリを取得し、英語版のSKILL.mdまたは中国語版のzh/SKILL.mdをClaudeのskillsディレクトリへコピーする。その後、AIエージェントにSeedance 2.0動画プロンプトの作成を依頼する。

## 変更履歴

- 2026-12-22: 初回登録
