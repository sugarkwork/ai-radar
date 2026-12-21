---
name: "Codex Team Orchestrator"
genre: "agent-framework"
url: "https://github.com/ajjucoder/codex-team-orchestrator"
repo: "ajjucoder/codex-team-orchestrator"
license: "MIT"
language: "TypeScript"
created: "2026-02-11"
updated: "2026-02-13"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 698
archived: false
stars: 1
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134576540054687844"]
fetched_at: "2026-12-21T03:58:51.083322+00:00"
---

# Codex Team Orchestrator

## 出来ること

- READMEによると、Codex主導の制御プレーンと専門ワーカーのチーム、共有メッセージバス、タスクボード、成果物交換、調停を備える複数エージェント調整ランタイム。`fast`、`default`、`deep`のYAML動作プロファイルを切り替えられ、`max_threads=6`の上限内で適応的にfan-outする構成を掲げている。READMEは「production-ready」と表現しているが、ここでは作者側の説明として扱う。

## 目的・背景

- Codexなどのコーディングエージェントにチーム協調機能を導入し、計画、実装、レビュー、テストなどの作業を複数エージェントで調整するためのリポジトリ。READMEでは、通常の既定動作はホスト主導のオーケストレーションで、managed runtimeは設定で明示的に有効化すると説明している。

## 依存関係

- READMEはTypeScript中心の構成とnpmコマンドを示している。その他の依存関係は添付READMEから確認できない。

## 実行条件

- README記載の導入先はCodex、Claude Code、または他のコーディングAIエージェント環境。既定またはカスタムの`CODEX_HOME`に対応すると記載されている。README記載の手順は`./scripts/install.sh`、`./scripts/check-config.sh`を実行し、`~/.codex/skills/agent-teams/SKILL.md`（または同等の`CODEX_HOME`配下）にskillがあることを確認する。導入後は新しいチャットで`use agents team <objective>`を使う。実行確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、コーディングエージェントへ「Use this repository as the source of truth and install the Agent Teams skill」と依頼する。続けて`./scripts/install.sh`、`./scripts/check-config.sh`を実行し、skillファイルの配置を確認する。新しいチャットを開き、`use agents team <objective>`で起動する。READMEには任意の検証として`npm run test:unit:ts && npm run test:integration:ts`も記載されている。

## 変更履歴

- 2026-12-21: 初回登録
