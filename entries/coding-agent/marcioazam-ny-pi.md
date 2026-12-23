---
name: "ny-pi"
genre: "coding-agent"
url: "https://github.com/marcioazam/ny-pi"
flags: ["unverified"]
risk_notes: "READMEによればNycodeのコアに統合済み。比較結果は作者の報告であり独立検証は未確認。ガードは一部の間接的なシェル実行を検知せず、サンドボックスとして扱えない。添付範囲ではインストール手順と依存関係の全容は不明。"
repo: "marcioazam/ny-pi"
stars: 4
forks: 1
open_issues: 0
size_kb: 2543
language: "Python"
created: "2026-11-13"
updated: "2026-11-22"
archived: true
license: "MIT"
commits_30d: 0
commits_90d: 60
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122947972052771227"]
fetched_at: "2026-12-23T22:24:02.749703+00:00"
---

# ny-pi

## 出来ること

- Piにラッパー、拡張、フック、スキル、エージェント、インストーラーを提供する。作者は同一モデルで素のPiおよびClaude Codeと比較している。

## 目的・背景

- コーディングエージェントの実行を補助し、タスク成功率・費用・速度を比較する。作者報告ではTerminal-Bench 2.0で素のPiより成功率が7.9ポイント高く、費用は1.30倍。Claude Codeに対する精度の優位性は示されていない。

## 依存関係

- READMEではPi 1.5.2、pi-code 1.7.0を固定。サードパーティー依存はthird-party.jsonを参照。

## 実行条件

- 旧名称pi-harnessの識別子が残り、PI_HARNESS_*環境変数などを使用する。OSや必要ランタイムの詳細は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリのREADMEで固定バージョンと設定を確認する。添付範囲には具体的なインストールコマンドが掲載されていないため、実行手順は未確認。

## 変更履歴

- 2026-12-23: 初回登録
