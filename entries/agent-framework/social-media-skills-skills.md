---
name: "Social Media Skills"
genre: "agent-framework"
url: "https://github.com/social-media-skills/skills"
repo: "social-media-skills/skills"
license: "MIT"
language: "Shell"
created: "2026-07-16"
updated: "2026-10-15"
forks: 123
open_issues: 12
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1680
archived: false
flags: ["unverified"]
risk_notes: "投稿に列挙された各ツールと本リポジトリの収録内容が一致するかは、添付READMEから確認できない。READMEにある機能・効果の説明は配布者の記述であり、独立した動作確認ではない。"
stars: 653
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:30:32.557027+00:00"
---

# Social Media Skills

## 出来ること

- READMEは、ソーシャルメディア運用向けの106スキルを14トピックで提供すると説明している。戦略、計画、文章作成、動画、デザイン、成長支援、コミュニティ、分析などを扱い、スキル間で作業をつなぐ構成としている。これらは配布者による説明で、個別機能の独立検証は確認できない。

## 目的・背景

- READMEによると、ブランド情報や文体を参照しながら投稿企画・作成・公開準備を進め、一般的な助言より実作業に使えるスキルを提供することを目指している。公開や投稿は利用者の明示的な確認後に行う設計だと配布者は説明している。

## 依存関係

- READMEに記載された導入経路は、skills CLI、SkillKit、Claude Codeプラグイン、手動コピー、ClaudeアプリへのスキルZIPのアップロードなど。CLIや手動コピーの一部手順はNode.js/npm系コマンドやGit、コピー先のエージェント環境を前提とする。

## 実行条件

- READMEはClaude Code、Claude Desktop、Claudeアプリ、OpenClaw、Hermes Agent、およびAgent Skills規約を読み込む他のエージェントフレームワークでの利用方法を案内している。ClaudeアプリへのZIPアップロードには設定でコード実行を有効にする必要があると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code向けには `npx skills add social-media-skills/skills -g -a claude-code -s '*' -y` を実行する手順がREADMEにある。特定スキルだけの場合は `-s '*'` をスキル名に置き換える。手動導入ではリポジトリをcloneし、`skills/` 内のスキルを `~/.claude/skills/` にコピーする方法も記載されている。

## 変更履歴

- 2026-12-22: 初回登録
