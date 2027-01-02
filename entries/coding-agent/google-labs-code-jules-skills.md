---
name: "Jules Agent Skills"
genre: "coding-agent"
url: "https://github.com/google-labs-code/jules-skills"
repo: "google-labs-code/jules-skills"
license: "Apache-2.0"
stars: 123
language: "TypeScript"
created: "2026-01-16"
updated: "2026-06-04"
forks: 27
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 55
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、このプロジェクトはGoogleの公式サポート対象ではない。掲載された機能はREADMEの説明に基づき、独立した動作確認はしていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RealMarvelX/status/2130311367655670246"]
fetched_at: "2027-01-02T02:35:17.905520+00:00"
---

# Jules Agent Skills

## 出来ること

- Jules SDK向けのAgent Skillsを配布するリポジトリ。掲載例の`automate-github-issues`は、未解決のGitHub issueを分析し、実装タスクを計画して、修正を行う複数のJules coding agentへ作業を割り当てる。

## 目的・背景

- Agent Skillsのオープン標準に沿ったスキルを提供し、Antigravity、Gemini CLI、Claude Code、Cursorなどのcoding agentとの互換性を意図している。READMEはGoogleの公式サポート製品ではないと明記している。

## 依存関係

- README記載の導入には`skills` CLIを使う。リポジトリ内の各スキルは`SKILL.md`、`scripts/`、`resources/`、`assets/`などを含む構成として説明されている。

## 実行条件

- READMEでは、`skills` CLIが利用中のcoding agentを検出して適切なディレクトリへ配置すると説明されている。個別のOS要件や、各スキルの追加依存関係はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 一覧確認: `npx skills add google-labs-code/jules-skills --list`。掲載スキルの導入例: `npx skills add google-labs-code/jules-skills --skill automate-github-issues --global`。

## 変更履歴

- 2027-01-02: 初回登録
