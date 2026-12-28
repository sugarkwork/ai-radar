---
name: "LinkedIn Marketing Skills for Claude Code and Codex"
genre: "coding-agent"
url: "https://github.com/sergebulaev/linkedin-skills"
repo: "sergebulaev/linkedin-skills"
license: "MIT"
stars: 8076
language: "Python"
created: "2026-04-14"
updated: "2026-12-23"
forks: 1152
open_issues: 26
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 50
size_kb: 2314
archived: false
flags: ["unverified"]
risk_notes: "投稿の効果、アルゴリズム評価、AI検出器への反応に関する記述はREADME上の作者の説明で、独立した効果検証は確認していません。OpenClaw用手順には投稿操作に使うとされるクライアントの説明がありますが、その動作や安全性は未確認です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/divid_lu49394/status/2137324800087622047"]
fetched_at: "2026-12-28T00:59:03.035709+00:00"
---

# LinkedIn Marketing Skills for Claude Code and Codex

## 出来ること

- READMEによると、LinkedIn向けに投稿、コメント、返信の下書き、投稿文の監査、文章の書き換え、コンテンツ計画、プロフィール改善などを支援する12個のスキルを収録。下書きを提示し、公開前に利用者の承認を待つ設計と説明されています。これらの機能と効果は作者の説明であり、独立検証は未確認です。

## 目的・背景

- Claude CodeおよびCodex向けのLinkedInマーケティング用スキル集です。READMEでは、利用者の声やルールを使って文章を作成・確認し、公開前に人が確認する用途を案内しています。

## 依存関係

- README記載の利用先はClaude Code、Codex、claude.ai、Claude Desktop、OpenClaw、Hermes Agent、およびSKILL.mdを読むエージェントです。ClaudeのSkills/Pluginsには有料プラン（Pro、Max、Team、Enterprise）とコード実行が必要とREADMEに記載。その他の利用先のアカウント条件や外部サービス条件はREADMEから確認できません。

## 実行条件

- Claude Code/Codexではプラグインの追加、またはリポジトリのクローンによる利用手順が記載されています。Windowsではシンボリックリンクを利用する設定が必要で、READMEはDeveloper Modeまたは昇格シェルとGit設定、あるいはディレクトリジャンクションを案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex CLIの場合、README記載の手順は `codex plugin marketplace add sergebulaev/linkedin-skills` に続けて `codex plugin add linkedin-skills@linkedin-skills`。任意のSKILL.md対応エージェント向けには `npx skills add sergebulaev/linkedin-skills` も案内されています。

## 変更履歴

- 2026-12-28: 初回登録
