---
name: "SkillHone"
genre: "agent-framework"
url: "https://github.com/Tencent/SkillHone"
repo: "Tencent/SkillHone"
stars: 226
forks: 20
open_issues: 9
size_kb: 3462
language: "TypeScript"
created: "2026-06-09"
updated: "2026-11-04"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 23
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136061973838057488"]
fetched_at: "2026-12-25T00:56:02.859737+00:00"
---

# SkillHone

## 出来ること

- Skill実行中の失敗を記録し、SKILL.md、スクリプト、参照資料、アセット、テストの修正をGit差分にまとめる。回帰テストと修復実行の結果をローカルPRに関連付け、SkillごとのWikiに判断履歴を保存する。READMEによれば、レビューが既定で、自動ローカルマージはテスト通過を条件とする任意設定。リモートへのpushは別操作。

## 目的・背景

- 参照ファイルの欠落、スクリプトの故障、古い指示やAPI変更などを、再現可能な修復記録として残す。実作業中の障害を扱う保守と、固定データセットと検証器を使う評価駆動の最適化を区別している。Phoenix tracingの公開例では、欠落した4文書を起点に障害、回帰テスト、修復証拠を追う。

## 依存関係

- GitとCLI対応のコーディングAgentを利用する。READMEはCodex、Claude Code、Cursor、Pi、ZCodeを例示している。DeepSeek Harnessは任意の修復実行器で、現在のAgentによる修復では不要。個別パッケージのバージョンは添付READMEに記載されていない。

## 実行条件

- CLI対応Agentで利用する。新規導入時の修復担当は現在のAgentとなり、そのモデルとアカウントを維持する。修復は分離ブランチで行い、ホストがコミットされた修復と関連テストを確認してからPRを作成する。対応OSや最低バージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. コーディングAgentに https://github.com/Tencent/SkillHone の docs/install/skillhone.md に従ってインストールするよう指示する。
2. CLIとSkillsを現在のAgentで利用可能にし、README指定の --install-links=true を含むGitインストールコマンドを使わせる。
3. インストールを検証する。端末から導入する場合は https://github.com/Tencent/SkillHone/blob/main/docs/install/skillhone.md を参照する。
4. 修復後はローカルPR、関連テスト、判断履歴を確認する。

## 変更履歴

- 2026-12-25: 初回登録
