---
name: "pi-persistent"
genre: "coding-agent"
url: "https://github.com/amidrent/pi-persistent"
repo: "amidrent/pi-persistent"
license: "MIT"
stars: 3
language: "TypeScript"
created: "2026-12-17"
updated: "2026-12-20"
forks: 2
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 7869
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2133819573686145429"]
fetched_at: "2026-12-24T13:30:12.624018+00:00"
---

# pi-persistent

## 出来ること

- Piに目標、検証方法、成果物を指定し、ターンをまたいで作業を続ける拡張。停止時にチェックを実行し、失敗時はその証拠を次のターンへ渡す。検証が通り、ワークスペースの変更または指定成果物も確認できた場合に目標を自動完了する。対応Astraモデル向けの永続推論モードも備える。これらはREADMEに記載された機能説明であり、独立した実用性・再現性の確認はない。

## 目的・背景

- Piで目標と検証を指定し、複数ターンにわたる作業を継続することを目的とする。READMEのデモ説明では、作者が用意した段階的な録画で、AstraがHTTP 413処理を修正し、2つのテスト通過後に目標を完了したとしている。これは作者の説明であり、独立実測ではない。

## 依存関係

- README記載のPi peer依存は `@earendil-works/pi-coding-agent`、`@earendil-works/pi-agent-core`、`@earendil-works/pi-ai`、`@earendil-works/pi-tui`（いずれも1.10.0以上）、および `typebox`（1.0.0以上）。別途インストールするランタイム依存はないとREADMEに記載。

## 実行条件

- READMEではPi 1.10.0以上、Node.js 22.19.0以上が必要とされる。検証機能はPOSIXシェルとプロセスグループを使用する。永続推論の仮想モデルは各自のプロバイダーの物理 `gpt-6.3-astra` にルーティングされる。ほかのモデルでもセッション内の目標ループを使えるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Pi 1.10.0以上、Node.js 22.19.0以上の環境で `pi install npm:pi-persistent` を実行する。単一セッションだけ試す場合は `pi -e npm:pi-persistent`。2. `/goal --persistent --verify "npm test" --deliverable dist/report.json Fix the report generator and rebuild the sample report` のように目標、検証コマンド、成果物を指定する。3. Piが停止点で検証を実行し、失敗時は証拠を次のターンへ渡す。READMEは、目的全体をカバーする検証を選ぶよう注意している。

## 変更履歴

- 2026-12-24: 初回登録
