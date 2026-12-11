---
name: "deepseek-harness-jev"
genre: "agent-framework"
url: "https://github.com/luobosibing2/dsh-jev-plugin"
repo: "luobosibing2/dsh-jev-plugin"
license: "MIT"
stars: 218
language: "JavaScript"
created: "2026-09-27"
updated: "2026-11-27"
forks: 21
open_issues: 2
commits_30d: 20
commit_cadence: "daily"
commits_90d: 92
size_kb: 3122
archived: false
flags: ["unverified"]
risk_notes: "unverified。実用性および再現性は未確認。READMEは初期段階のプラグインであり、APIとモデル判断は正しさを保証しないと説明している。一般的な判断精度やタスク上の安定した効果は確認されていない。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/GitTrend0x/status/2121234250112389441"]
fetched_at: "2026-12-11T13:21:04.615675+00:00"
---

# deepseek-harness-jev

## 出来ること

- DeepSeek Harness（DSH）にJevまたはLuna Decisionsを判断モデルとして接続し、スキル選択、ファイル順位付け、進捗・完了確認、Goal監督、指示のリマインダー、共有情報の訂正、ログの取捨選択、ワークスペース承認補助、記録済み段階のナビゲーションなどを行う。12機能は個別に設定でき、すべて初期状態で無効。メインモデルは引き続き計画、回答生成、標準ツール呼び出しを担う。READMEは判断結果を正しさの保証とはしていない。

## 目的・背景

- DSHの公開Cordis／DSHプラグインAPIを使い、ホストソースを変更せずにJevまたはLuna Decisionsの判断をDSHの各拡張点に接続する独立コミュニティプロジェクト。DeepSeekまたはJevの公式リリースではない。READMEは初期段階のプラグインと説明している。

## 依存関係

- DeepSeek Harness（DSH）と、判断サービスとしてのJevまたはLuna Decisionsへの接続が前提。Jev／Luna DecisionsはOpenRouterまたはOpenAI経由で利用可能とREADMEに記載。メインモデルはDSH側で別途設定する。対応するDSHバージョン範囲があり、公開DSH 0.2.2-alpha.2にはinterjection routingに必要なAgent.interruptResponse()機能がないため、そのHostでは同機能を無効にする必要がある。

## 実行条件

- 機能を有効化するにはJev設定画面で個別に設定する。インストールだけでは機能は有効にならない。大半のエージェント向け機能は稼働中のWeb root sessionを対象とする。interjection routingはHostが公開Agent.interruptResponse()機能を備える場合に限り利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは「Install through the Web UI (recommended)」を案内している。インストール後、Jev設定画面で接続と利用する機能を設定する。全機能は初期状態で無効で、必要なものを個別に有効化する。DSH側のメインモデル設定は別途行う。

## 変更履歴

- 2026-12-11: 初回登録
