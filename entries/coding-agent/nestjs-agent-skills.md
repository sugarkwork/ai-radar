---
name: "NestJS agent skills"
genre: "coding-agent"
url: "https://github.com/nestjs/agent-skills"
repo: "nestjs/agent-skills"
license: "MIT"
stars: 196
language: "JavaScript"
created: "2026-11-20"
updated: "2026-12-09"
forks: 10
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 15
size_kb: 132
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/nestframework/status/2123741121482489930"]
fetched_at: "2026-12-25T21:19:48.489588+00:00"
---

# NestJS agent skills

## 出来ること

- NestJSアプリの作成・拡張、エンドポイント、認証・認可、データ永続化、テスト、本番運用に関する6種類のAgent Skillsを提供する。READMEでは、現行APIやNestのfirst-party package、テストを通過しても起こりうる実装上の誤りにエージェントが対応するための資料として説明されている。

## 目的・背景

- モデルの学習データに含まれない新しいAPIやNestJS固有の実装知識を、コーディングエージェントが参照できるようにすることを目的としている。

## 依存関係

- READMEにはnpm経由の導入、GitHubリポジトリからの手動コピー、Claude Code plugin、Gemini CLI extensionなど複数の導入経路が記載されている。

## 実行条件

- READMEの互換性欄ではNestJS 12とNode.js 20以降向けとしている。レシピの実行確認対象としてNest 12.5.1などのパッケージ版が列挙されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象プロジェクトで `npx @nestjs/skills add` を実行すると、既定では `.agents/skills/` に全スキルをコピーする。配置先や対象エージェントは `--agent`、一部のスキルだけの導入はスキル名指定で選べる。

## 変更履歴

- 2026-12-25: 初回登録
