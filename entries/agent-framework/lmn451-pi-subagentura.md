---
name: "pi-subagentura"
genre: "agent-framework"
url: "https://github.com/lmn451/pi-subagentura"
repo: "lmn451/pi-subagentura"
license: "MIT"
language: "TypeScript"
created: "2026-04-26"
updated: "2026-12-27"
forks: 7
open_issues: 54
commits_30d: 50
commit_cadence: "daily"
commits_90d: 100
size_kb: 11464
archived: false
flags: ["unverified"]
risk_notes: "READMEは、ワークフロースクリプトを信頼できる作者のJavaScriptとして扱い、VMはセキュリティ境界ではないため未信頼コードを実行しないよう説明している。また、workflowのbudget未指定時は完了出力トークン数の非常に大きい上限が設定され、コスト・実行時間のリスクがあると記載されている。"
stars: 30
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131645360736977000"]
fetched_at: "2026-12-27T13:22:03.923351+00:00"
---

# pi-subagentura

## 出来ること

- Piの親エージェントから作業を委譲し、tmux、Zellij、Herdr、WezTerm、cmux、kittyなどで実際の子Piセッションを監視・接続・継続できます。再利用可能なワークフロー、バックグラウンド委譲、並列実行やパイプライン、ワークフローの状態表示・キャンセル機能もREADMEに説明されています。

## 目的・背景

- 親Piエージェントにタスクを渡し、専門エージェントへのルーティングや再利用可能なワークフローを使って作業チームを組ませる拡張です。READMEでは、通常のルーティング用`--orchestratorv2`と、明示的にワークフローを選ぶ`--orchestrator`を区別しています。

## 依存関係

- README記載の必須条件はPi SDK 1.2.0以降およびNode.js 22.23.2以降です。子エージェントのプロセス実行先として複数のターミナル多重化環境を挙げ、利用できない場合はin-process実行へフォールバックすると説明しています。

## 実行条件

- PiにnpmパッケージまたはGitHubから導入して利用します。READMEは通常の導入、プロジェクト単位の導入、単回実行の例を掲載しています。ワークフローのバックグラウンドジョブは親セッションに紐づき、reload・resume・quit・新規セッションでキャンセルされると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 単回実行の例は`pi -e npm:pi-subagentura --orchestratorv2`です。ワークフロー利用では`pi --orchestrator`を起動し、`/workflow review the authentication layer`のように指示します。保存済みワークフローの実行には`/workflows`を使います。

## 変更履歴

- 2026-12-27: 初回登録
