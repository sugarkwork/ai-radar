---
name: "CORAL"
genre: "agent-framework"
url: "https://github.com/Human-Agent-Society/CORAL"
repo: "Human-Agent-Society/CORAL"
license: "Apache-2.0"
stars: 1225
language: "Python"
created: "2026-03-16"
updated: "2026-10-19"
forks: 153
open_issues: 36
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 79979
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順を掲載。独立した実機検証は未実施のため、実用性・再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131904386225860915"]
fetched_at: "2026-12-27T08:17:00.388523+00:00"
---

# CORAL

## 出来ること

- 公式READMEによると、複数のコーディングエージェントをそれぞれのgit worktreeで実行し、試行・メモ・スキルなどの共有状態を通じて協調させる。grader daemonがコミットを評価する。対応エージェントとしてClaude Code、Codex、DeepSeek Harness、Cursor Agent、Kiro、OpenCode、Piを挙げている。

## 目的・背景

- コードベースとgraderを与え、エージェントによる実験、評価、共有知識を用いた反復改善を行うための自律型マルチエージェント基盤として説明されている。

## 依存関係

- READMEはPython 3.11以上を掲げ、インストールスクリプトがuv tool installで最新リリースを導入すると説明している。利用するエージェントは個別にインストールし、認証する必要がある。

## 実行条件

- README記載の対応エージェントを個別に導入・認証する。Harborを使う一部のgraderではDockerが必要で、その場合CORAL自体はホスト上で実行する（Docker-in-Dockerは非対応）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `curl -fsSL https://raw.githubusercontent.com/Human-Agent-Society/CORAL/main/install.sh | sh` でインストールし、`coral init my-task` でタスクを作成。続けて `cd my-task && coral start -c task.yaml` でエージェントを起動する。

## 変更履歴

- 2026-12-27: 初回登録
