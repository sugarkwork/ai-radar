---
name: "ClawTeam"
genre: "agent-framework"
url: "https://github.com/HKUDS/ClawTeam"
repo: "HKUDS/ClawTeam"
license: "MIT"
stars: 5567
language: "Python"
created: "2026-03-17"
updated: "2026-05-09"
forks: 754
open_issues: 35
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9641
archived: false
flags: ["unverified"]
risk_notes: "READMEはエージェント連携や自律的な成果をうたっているが、提示された資料では独立した実測や再現条件を確認できない。記載された機能説明と利用例はREADMEの記述として扱う。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ziven_Coder/status/2125555735073575319"]
fetched_at: "2026-12-28T22:47:06.693672+00:00"
---

# ClawTeam

## 出来ること

- 複数のCLIエージェントをチームとして起動し、タスクを割り当て、CLI経由で連絡・進捗確認する。READMEは各ワーカーにgit worktree、tmux window、identityを割り当てる例や、tmux表示とWeb UIによる監視例を示している。

## 目的・背景

- READMEでは、個別に動作するエージェントの複雑な作業を、チームで分割・共有・調整する用途を掲げている。自律的な調整や成果に関する説明はプロジェクトの主張であり、提示資料から独立検証は確認できない。

## 依存関係

- READMEにはPython ≥3.10、Typer CLI、ファイルまたはZeroMQ P2Pの通信方式が記載されている。個別環境で必要となる追加依存は、提示資料の範囲では確認できない。

## 実行条件

- READMEのバッジにはPython ≥3.10とある。利用エージェントとしてClaude Code、Codex、OpenClaw、nanobot、Cursorおよび任意のCLIエージェントを挙げている。各エージェントの必要条件や対応バージョンは提示資料に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リーダーから `clawteam spawn --team my-team --agent-name worker1 --task "Implement auth module"` を実行してワーカーを起動する。ワーカーは `clawteam task list my-team --owner me` でタスクを確認し、`clawteam inbox send my-team leader "Auth done. All tests passing."` で報告する。監視例は `clawteam board attach my-team` または `clawteam board serve --port 8080`。

## 変更履歴

- 2026-12-28: 初回登録
