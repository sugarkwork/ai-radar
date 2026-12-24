---
name: "Skills For Real Engineers (utarn/engineer-skills)"
genre: "coding-agent"
url: "https://github.com/utarn/engineer-skills"
repo: "utarn/engineer-skills"
license: "MIT"
stars: 49
language: "Shell"
created: "2026-06-18"
updated: "2026-11-24"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 69
size_kb: 4462
archived: false
flags: ["unverified"]
risk_notes: "スキルの効果や作者が述べる設計上の利点は、READMEの記述に基づくもので独立検証されていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133985143836528779"]
fetched_at: "2026-12-24T06:26:23.113976+00:00"
---

# Skills For Real Engineers (utarn/engineer-skills)

## 出来ること

- READMEでは、Claude Code、Codex、GitHub Copilot、Gemini CLIなどにエージェントスキルを導入できると案内している。例として、要件を聞き出す `/grill-me`、共有用語や設計判断の文書化を支援する `/grill-with-docs`、TDDを案内する `/tdd` が挙げられている。これらは作者による説明で、効果は独立検証されていない。

## 目的・背景

- 作者は、エージェントとの要件のずれ、プロジェクト内の用語の不統一、コードのフィードバック不足を課題として挙げ、小さく適応・組み合わせできるスキルを提供する目的を説明している。

## 依存関係

- READMEに依存関係の明記はない。導入方法として各エージェントのCLIコマンドや `npx skills@latest` が示されている。

## 実行条件

- READMEにはClaude Code、Codex、GitHub Copilot、Gemini CLIおよびその他のエージェント向けの導入手順がある。OSや最低バージョンの指定はREADMEに見当たらない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象エージェント向けのREADME記載コマンドでスキルを導入し、エージェント上で `/setup-utarn-skills` を一度実行する。セットアップでは、課題管理先、トリアージ用ラベル、作成文書の保存先を尋ねるとREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
