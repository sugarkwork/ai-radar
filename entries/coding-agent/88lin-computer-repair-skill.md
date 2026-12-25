---
name: "Computer Repair Skill"
genre: "coding-agent"
url: "https://github.com/88lin/computer-repair-skill"
repo: "88lin/computer-repair-skill"
license: "AGPL-3.0"
stars: 775
language: "Python"
created: "2026-07-26"
updated: "2026-12-24"
forks: 76
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 14
size_kb: 852
archived: false
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ruyi3699/status/2123665143766933990"]
fetched_at: "2026-12-25T11:29:10.257123+00:00"
---

# Computer Repair Skill

## 出来ること

- READMEでは、Windows・macOS・Linuxおよび複数OS共通のコンピューター診断・修復手順を提供すると説明されています。ネットワーク、性能、ストレージ、アプリ、起動、セキュリティなどの領域を対象とし、64個の専門Playbookを問題に応じて読み込む構成とされています。作者の説明では、証拠を先に確認し、変更前に計画を提示して確認を待ち、実行後に検証・記録する方針です。

## 目的・背景

- コンピューターの故障や設定上の問題に対し、Agentが症状だけから原因を決めつけず、システム状態・ログ・設定・ハードウェア情報などを確認して修復手順を案内することを目的とするSkillです。READMEは、削除・インストール・権限昇格・再起動・パーティションやサービスの変更など、状態を変える操作では影響・復旧方法・検証案を示す方針を説明しています。これらはREADMEに記載された設計・機能の説明であり、独立した実機検証結果ではありません。

## 依存関係

- READMEによると、Skill本体は主にMarkdown/YAMLリソースで、専用デスクトップアプリ、追加モデル、専用クラウドAPIを必要としません。任意のGitストレージ監査スクリプトを実行する場合は、ホストにPython 3.10以降とGitが必要とされています。Skills CLIによる導入にはNode.jsとnpmが必要と説明されています。

## 実行条件

- READMEではCodex、Claude Code、OpenClawなどAgent Skillsに対応するツールでの利用を案内しています。AgentがGitHubへアクセスし、ローカルファイルを読み取り、必要なインストールコマンドを実行できることが導入時の条件として記載されています。チャットのみでローカルファイルや端末を扱えないクライアントでは、READMEの説明上、代行インストールはできません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Skillを導入した後、利用者は「Windows 11のCドライブがほぼ満杯。まず読み取り専用で容量の大きい項目を調べ、削除は確認するまで行わない」のように、OS・症状・制約・希望する対応をAgentへ伝えます。READMEが示す標準手順は、OSと制約の確認、証拠の取得、原因候補の説明、最小限の変更計画、利用者の確認、実行、検証と記録です。導入方法としてSkills CLI、同梱インストーラー、手動コピーも記載されています。

## 変更履歴

- 2026-12-25: 初回登録
