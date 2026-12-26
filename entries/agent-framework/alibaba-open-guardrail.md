---
name: "OpenGuardrail"
genre: "agent-framework"
url: "https://github.com/alibaba/open-guardrail"
repo: "alibaba/open-guardrail"
license: "Apache-2.0"
stars: 291
language: "Go"
created: "2026-11-04"
updated: "2026-12-26"
forks: 31
open_issues: 5
commits_30d: 91
commit_cadence: "daily"
commits_90d: 100
size_kb: 6424
archived: false
flags: ["unverified"]
risk_notes: "READMEではv1alpha1 previewと記載。機能説明やデモはリポジトリ作者による記述で、独立した実機検証は未実施。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132803028000681985"]
fetched_at: "2026-12-26T09:44:26.378902+00:00"
---

# OpenGuardrail

## 出来ること

- エージェントが操作する前に、宣言的なポリシーに基づいて証拠を検証し、期限付きのALLOWまたはDENY判定を要求する。READMEではCLIフック、stdio MCPサーバーのプロキシ、シナリオパック、CI/CDやロールアウト向け連携を案内している。

## 目的・背景

- READMEは、静的ルールだけでは業務上の不変条件や複数ソースにまたがる文脈の確認が難しいケースを対象として説明している。プロジェクトの説明では、エージェントが証拠を提出し、独立した読み取り専用評価器が調査し、ゲートが実行可否を決める構成。ステータスはv1alpha1 preview。

## 依存関係

- ソースからビルドする場合はGoが必要。READMEのバッジではGo 1.27+とされ、正確なバージョンはgo.modを参照するよう案内されている。シナリオごとに独立した評価器を接続でき、例としてCIジョブ、レビューCLI、独自検証器を挙げている。

## 実行条件

- ネイティブリリースの導入対象はmacOSまたはLinuxのarm64/amd64。READMEにはcurl経由のインストールと、Git clone後にmake buildする手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. macOS/Linux arm64/amd64ではREADME記載のインストールスクリプトを使うか、Goでソースをビルドする。2. 対象のGitプロジェクト内で `guardrailctl hook add --command 'artifact promote' --spec "$spec"` を実行して例のポリシーを登録する。3. `guardrailctl hook check --command 'artifact promote --env staging'` で確認する。READMEの説明では初回チェックは終了コード2でブロックし、必要な証拠と次のprepareコマンドを表示する。MCPサーバーを保護する例として `guardrailctl mcp --tool promote_artifact --spec "$spec" -- /absolute/path/to/artifact-mcp` も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
