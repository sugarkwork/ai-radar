---
name: "AutoPilotPM"
genre: "finance-quant"
url: "https://github.com/recogardtech/AutoPilotPM"
repo: "recogardtech/AutoPilotPM"
license: "MIT"
stars: 126
language: "TypeScript"
created: "2026-09-28"
updated: "2026-12-14"
forks: 29
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 7036
archived: false
flags: ["unverified"]
risk_notes: "実口座への接続、コマンド実行、取引送信が可能とREADMEに記載。READMEはdry-runでの開始を推奨している。戦略の収益性・バックテスト条件・実運用実績は確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KLin3s/status/2132878098903306606"]
fetched_at: "2026-12-26T09:14:15.548369+00:00"
---

# AutoPilotPM

## 出来ること

- READMEによると、予測市場、暗号資産の現物・先物、Solana/EVM DeFi等の調査・自動化に対応するセルフホスト型ワークスペース。Dashboard、CLI、REST/WebSocket API、MCPを備え、注文板調査、アービトラージ調査、バックテスト、ポートフォリオ追跡、リスク管理などを掲げる。118以上の戦略・プリセットと120以上の同梱スキル等も記載されている。これらの機能・効果はREADME上の説明であり、独立した実運用検証ではない。

## 目的・背景

- 市場調査、自動売買、ポートフォリオ運用をローカル環境にまとめることを目的とするプロジェクト。READMEでは、実口座への接続、コマンド実行、取引送信が可能と説明し、利用前にdry-runで動作を把握するよう推奨している。

## 依存関係

- README記載の基本要件はNode.js 22以上。一部の取引所・マイニング連携にはPython 3も必要。設定には利用する連携に必要な認証情報を追加する。

## 実行条件

- READMEの手順はnpm経由のグローバル導入、ソースからのビルド、Docker Composeの3通り。ローカル状態は既定で`~/.autopilot/`に保存される。Compose設定はDashboardを`127.0.0.1:18789`のみで公開すると記載。UI言語として日本語を含む複数言語をREADMEが列挙している。

対応言語: READMEはUI言語としてEnglish、Chinese、Spanish、Japanese、Korean、German、French、Portuguese、Russian、Arabicを列挙。（出典: https://github.com/recogardtech/AutoPilotPM）
日本語対応: README上、日本語はUI言語として対応。自然言語でのAI入力・出力における日本語対応範囲は記載から確認できない。（出典: https://github.com/recogardtech/AutoPilotPM）

## 最短手順

- README記載の基本手順は、Node.js 22以上の環境で`npm install -g https://github.com/recogardtech/AutoPilotPM/releases/latest/download/autopilot.tgz --loglevel=error`を実行し、続けて`autopilot onboard`、`autopilot start`を実行する。READMEは利用開始時にdry-runモードを使うよう推奨している。

## 変更履歴

- 2026-12-26: 初回登録
