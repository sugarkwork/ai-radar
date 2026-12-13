---
name: "Awesome Claude Skills"
genre: "coding-agent"
url: "https://github.com/travisvn/awesome-claude-skills"
repo: "travisvn/awesome-claude-skills"
license: "unknown"
stars: 16084
language: "unknown"
created: "2025-10-16"
updated: "2026-04-28"
forks: 2277
open_issues: 1037
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 41
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは確認できず不明。READMEではSkillsがClaudeの環境で任意のコードを実行できると注意喚起している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/yulan666/status/2131948525395329369"]
fetched_at: "2026-12-13T03:35:46.447076+00:00"
---

# Awesome Claude Skills

## 出来ること

- Claude Skillsの一覧や作成方法、Claude.ai・Claude Code CLI・Claude APIでの利用方法を案内するリポジトリ。READMEは、Skillsを指示・スクリプト・リソースを含むフォルダーとして説明し、Claudeが関連タスクに応じて読み込むとしている。

## 目的・背景

- Claudeの作業を繰り返し実行しやすくするSkillsや関連リソースを探すためのキュレーション一覧。コミュニティSkillについては、Claudeの環境で任意コードを実行できるとREADMEが警告している。

## 依存関係

- READMEに記載された利用方法はClaude.ai、Claude Code CLI、またはClaude API。個別Skillの依存関係は各配布元で確認が必要。

## 実行条件

- Claude.aiではSettings > CapabilitiesでSkillsを有効にし、一覧から選ぶかカスタムSkillをアップロードする。Team/Enterpriseでは管理者による組織全体の有効化が必要とREADMEに記載。Claude Code CLIでは`/plugin marketplace add anthropics/skills`でマーケットプレイスを追加するか、`/plugin add /path/to/skill-directory`でローカルディレクトリを追加する。APIでは`/v1/skills`エンドポイントを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のSkill作成方法の一つは、Claudeでskill-creatorを有効にし、「Use the skill-creator to help me build a skill for [your task]」と依頼して、ワークフローについての質問に答えること。READMEはその後Skill構成を生成すると説明している。動作は独立検証していない。

## 変更履歴

- 2026-12-13: 初回登録
