---
name: "Hermes Dojo"
genre: "agent-framework"
url: "https://github.com/Yonkoo11/hermes-dojo"
flags: ["unverified"]
risk_notes: "改善効果や、実際の環境で自動修正・自己進化が期待どおり機能するかは独立確認されていません。"
repo: "Yonkoo11/hermes-dojo"
stars: 198
forks: 18
open_issues: 1
size_kb: 178
language: "Python"
created: "2026-03-13"
updated: "2026-06-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119487363659538818"]
fetched_at: "2026-11-22T14:07:12.052276+00:00"
---

# Hermes Dojo

> 出典の確認日時: 2026-11-22 14:06 UTC ～ 2026-11-22 14:07 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Hermes Agentのstate.dbからセッションログを読み、ツールエラー、リトライの繰り返し、利用者の訂正や明示的な不満を分析して、スキルごとの成功率と弱点を整理します。弱点に応じたスキルの修正・新規作成や、弱いスキルへのGEPAによる自己進化を行い、CLIまたはTelegram向けのレポートを生成し、日ごとの指標を記録します。

## 目的・背景

- 作者は、エージェントが同じ失敗を繰り返し、スキルの成否や改善すべき対象が把握しにくい問題に対し、「measure → identify weakness → evolve → measure again → report」の改善サイクルを提供するものと説明しています。効果はREADME上の説明で、独立した実測結果は確認できていません。

## 依存関係

- README記載の要件はHermes Agent v0.2.0以上、Python 3.10以上、およびGEPAを使う場合のhermes-agent-self-evolutionです。

## 実行条件

- Hermes Agentのスキルとしてインストールして利用します。READMEには、夜間の自動実行にはHermesのcron scheduler、自己進化にはHermes AgentのSelf-evolution (GEPA) が使われるとあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、ディレクトリ内で`./install.sh`を実行することです。任意でデモデータを生成し、インストール先の`~/.hermes/skills/hermes-dojo/scripts`で`python3 demo.py --reset`を実行して全体パイプラインのデモを動かします。

## 変更履歴

- 2026-12-05: 初回登録
