---
name: "awesome-agent-tools"
genre: "coding-agent"
url: "https://github.com/bytedd/awesome-agent-tools"
repo: "bytedd/awesome-agent-tools"
license: "unknown"
stars: 0
language: "Python"
created: "2026-12-05"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 97
archived: false
flags: ["unverified"]
risk_notes: "投稿にある tech-guide-html の「109行」「ビルド不要・実行環境不要」「~/.codex/skills/ へコピーするだけ」という説明は、添付READMEでは確認できない。READMEの導入例はリポジトリ内のSkillディレクトリへのシンボリックリンクで、GitHubインストーラーを使う場合はコピー方式と説明されている。個別Skillの内容や投稿記載の行数・実行条件は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/qingbaibaibai/status/2130663766455177591"]
fetched_at: "2026-12-28T12:17:56.785825+00:00"
---

# awesome-agent-tools

## 出来ること

- READMEでは、CodexやClaude CodeなどのAgent向けSkill、MCP Tool（計画中）、全体プロンプト、Macの設定・開発環境ガイド、開発ツールのキャッシュ整理資料を収録すると説明している。Skillの例として、技術チュートリアルHTMLの生成、概念や原理の解説、macOS版微信のチャット記録エクスポートを挙げている。

## 目的・背景

- 個人用のAgent拡張をまとめたリポジトリ。Skillは各Agentのskillsディレクトリから参照できるようにし、リポジトリを唯一の更新元としてコピー後のバージョンずれを避ける構成をREADMEで説明している。

## 依存関係

- READMEは各SkillやMCPのディレクトリを自己完結型とし、入口ファイル、README、図示用SVGなどを含む構成を説明している。個別Skillの依存関係は添付READMEからは確認できない。

## 実行条件

- READMEの導入例は、SkillディレクトリをDeepSeek HarnessまたはCodexのユーザー単位skillsディレクトリへシンボリックリンクする方法と、Codexのskill-installerを使ってGitHubからコピーする方法。個別Skillの対応バージョンや投稿記載の実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、対象Skillのディレクトリを選び、リポジトリ内の `skills/<name>` を `~/.codex/skills/<name>` へシンボリックリンクする。GitHubからコピーして導入する場合は、Codexのskill-installerにリポジトリ `bytedd/awesome-agent-tools` と対象パス `skills/<name>` を指定する。

## 変更履歴

- 2026-12-28: 初回登録
