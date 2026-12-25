---
name: "BMad Method"
genre: "agent-framework"
url: "https://github.com/bmad-code-org/BMAD-METHOD"
repo: "bmad-code-org/BMAD-METHOD"
license: "unknown"
stars: 57384
language: "Python"
created: "2025-04-13"
updated: "2026-12-25"
forks: 6299
open_issues: 22
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 65790
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2133333304250192208"]
fetched_at: "2026-12-25T23:20:38.950800+00:00"
---

# BMad Method

## 出来ること

- READMEによると、BMad MethodはAIエージェントとワークフローを使って、ソフトウェア開発の企画・仕様・設計・チケット作成・実装を支援します。小規模な変更は直接ビルドに進み、大きな取り組みでは仕様、UX、アーキテクチャ、チケットを扱う構成です。

## 目的・背景

- READMEは、コーディング支援ツールが暗黙の前提をコードにしてしまう問題に対し、重要な判断を明示し、後続作業へ文脈を引き継ぐことを目的として説明しています。これらはプロジェクト作者の説明であり、独立した効果検証は示されていません。

## 依存関係

- README記載の推奨インストールでは、AIコーディングツール（skills対応）、uv、Node.js 22以降とnpm、Gitが必要です。Skills CLIを直接使う方法も掲載されています。

## 実行条件

- READMEはClaude Code、Codex、Cursorなどのskills対応AIコーディングツールを例示しています。推奨インストーラーは `npx bmad-method`、非対話形式の例は `npx bmad-method install -m method -t claude-code -y` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトで `npx bmad-method` を実行し、対話形式でモジュールとコーディングツールを選択します。READMEにはCI向けの非対話形式として `npx bmad-method install -m method -t claude-code -y` も記載されています。

## 変更履歴

- 2026-12-25: 初回登録
