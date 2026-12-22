---
name: "Rulebook"
genre: "coding-agent"
url: "https://github.com/disinfeqt/rulebook"
repo: "disinfeqt/rulebook"
stars: 27
forks: 4
open_issues: 0
size_kb: 17960
language: "Swift"
created: "2026-11-13"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 16
commits_90d: 66
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2122538023455719442"]
fetched_at: "2026-12-22T13:38:10.092668+00:00"
---

# Rulebook

## 出来ること

- CLAUDE.md、AGENTS.md、CLAUDE.local.mdを検出し、比較・編集・統合できる。重複ルール、壊れた参照、スキルの配置やバージョンの違いを検出する。Claude CodeまたはCodexのCLIを使った監査と、対象ファイルのGit差分確認にも対応する。

## 目的・背景

- 複数プロジェクトに分散した指示ファイルの不整合や重複を確認し、エージェントごとの読み込み関係を把握するためのmacOSアプリ。監査結果や統合案は著者の説明に基づく。

## 依存関係

- 監査と統合には既存のエージェントCLIとログインが必要。Claude CodeのPrompt Auditには2.1.283以降を使用する。ソースからのビルドにはXcode 26以降が必要。

## 実行条件

- macOS 14以降、Apple siliconまたはIntel Mac。監査は既存ログインの利用枠を消費する。Gitのプッシュにパスワード入力が必要な場合、アプリからは実行できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesのRulebook.zipを開き、RulebookをApplicationsへ移動する。
2. プロジェクトをまとめたフォルダを開く。
3. 対象ファイルを選び、CompareまたはAuditで確認する。
4. 統合する場合はMergeの結果を確認してから保存する。

## 変更履歴

- 2026-12-22: 初回登録
