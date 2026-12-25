---
name: "Agent Scripts"
genre: "coding-agent"
url: "https://github.com/steipete/agent-scripts"
repo: "steipete/agent-scripts"
stars: 7750
forks: 692
open_issues: 0
size_kb: 2373
language: "Shell"
created: "2025-11-08"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 12
commits_90d: 56
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xMovez/status/2136121766472827077"]
fetched_at: "2026-12-25T02:08:30.175179+00:00"
---

# Agent Scripts

## 出来ること

- 作者のワークスペースで使うAGENTS.MD、再利用可能なスキル、補助スクリプト、フックを管理する。sync-skillsはCodexとClaude Codeのスキル配置を同期し、validate-skillsはSKILL.mdのYAMLフロントマターと必須項目を検査する。

## 目的・背景

- エージェント向けの共通ルールとワークフローを一元管理し、複数のリポジトリやローカル環境で共有する。READMEによると、スキル名の衝突には優先順位があり、実在する配置先ファイルは保持される。

## 依存関係

- READMEはTypeScriptのシンボル解析とbrowser-toolsのビルドにBunを指定する。プロジェクト構造のSwift専用解析には追加パッケージが不要と記載されている。Peekabooスキルの同期には対応リポジトリのローカル配置が必要。

## 実行条件

- READMEはMacでのクローン後・スキル追加後にsync-skillsを実行する手順を示す。Claude Codeのスキル探索は一階層のSKILL.mdを対象とする。入れ子リンク修復は明示した名前だけを対象とし、dry-runはこの修復モードでのみ利用できる。並行変更に対する原子的な保護や途中失敗時のロールバックはない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートでscripts/validate-skillsを実行する。Macで共有スキルを配置する場合はscripts/sync-skillsを実行する。特定の入れ子自己リンクを修復する場合は、READMEの条件を確認し、scripts/sync-skills --repair-nested-self-links --dry-run -- 対象名 の順で事前確認する。対象を確認後、同じ引数から--dry-runを除いて実行する。

## 変更履歴

- 2026-12-25: 初回登録
