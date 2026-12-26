---
name: "Frontend Craft"
genre: "coding-agent"
url: "https://github.com/nattergabriel/frontend-craft"
repo: "nattergabriel/frontend-craft"
license: "unknown"
stars: 9
language: "unknown"
created: "2026-07-16"
updated: "2026-07-16"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 29
archived: false
flags: ["unverified"]
risk_notes: "READMEが説明する設計上の主張や検出頻度は、独立した実装・再現性の確認をしていない。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136756114490314891"]
fetched_at: "2026-12-26T23:10:19.482731+00:00"
---

# Frontend Craft

## 出来ること

- 新規のフロントエンドでは、デザイン方針を決め、デザインシステムを作り、実装を仕上げてから監査する手順を案内する。既存コードでは、現状を調査して同じ観点で監査し、作り直さずに修正する。READMEは、汎用的に見えるUIのパターン集、操作性・アクセシビリティ・性能のチェックリスト、タイポグラフィ・色・余白・動きの設計資料を収録すると説明している。

## 目的・背景

- READMEによると、生成されたUIにありがちな見た目の収束を避けるため、個々の見た目の選択を製品や利用者に結び付けて説明できるようにする。具体的な避けるべきパターンは変化するため、構造的な判断を中心にし、パターン集は更新が必要な資料として扱う。

## 依存関係

- READMEには外部依存関係の記載がない。

## 実行条件

- READMEは、スキル形式に対応するエージェント環境で使えると説明している。例としてClaude Codeのプロジェクトまたはユーザーのskillsディレクトリ、Codexなどの.agentsベースの環境のskillsディレクトリを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`skills/frontend-craft`を利用するエージェント環境のskillsディレクトリへコピーする。READMEではClaude Codeに`.claude/skills/`または`~/.claude/skills/`、Codexなどの.agentsベース環境に`.agents/skills/`を例示している。

## 変更履歴

- 2026-12-26: 初回登録
