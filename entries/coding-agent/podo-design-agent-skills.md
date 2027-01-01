---
name: "design-agent-skills"
genre: "coding-agent"
url: "https://github.com/podo/design-agent-skills"
repo: "podo/design-agent-skills"
license: "MIT"
stars: 52
language: "JavaScript"
created: "2026-05-22"
updated: "2026-12-07"
forks: 9
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 11
size_kb: 1084
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138002615732490294"]
fetched_at: "2027-01-01T12:10:24.705893+00:00"
---

# design-agent-skills

## 出来ること

- UI設計、モーション、Figma連携、アクセシビリティ、データ可視化、プレゼンテーションなどのデザイン関連スキルをカタログから検索・選択し、対応するAIコーディングエージェントへ導入できる。READMEではClaude Code、Cursor、Codex、OpenCodeなど30以上のエージェントを挙げている。

## 目的・背景

- デザインスキルをカテゴリやプロフィールから選び、必要なものを導入できるようにするカタログ。READMEによると、カタログ本体は軽量な索引で、スキル本体は必要に応じて取得する。

## 依存関係

- READMEにある導入例は `npx skills add` と `npx design-agent-skills` を使用する。

## 実行条件

- README記載のCLI導入手順を使う。対応するエージェントとしてClaude Code、Cursor、Codex、OpenCodeなどが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`npx design-agent-skills` で対話形式の選択画面を開く。または `npx design-agent-skills --picks` で推奨プロフィールを選び、`-g` を付けるとユーザースコープへ導入する。個別スキルは `npx design-agent-skills add <skill> -g` の形式で導入できる。

## 変更履歴

- 2027-01-01: 初回登録
