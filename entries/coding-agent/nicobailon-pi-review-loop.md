---
name: "Pi Review Loop"
genre: "coding-agent"
url: "https://github.com/nicobailon/pi-review-loop"
repo: "nicobailon/pi-review-loop"
stars: 113
forks: 14
open_issues: 8
size_kb: 1426
language: "TypeScript"
created: "2026-01-20"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2131282914423808094"]
fetched_at: "2026-12-27T20:16:31.634647+00:00"
---

# Pi Review Loop

## 出来ること

- Pi coding agentにレビューを繰り返し依頼するループを追加する。レビューで問題を修正した場合は次のレビューを続け、問題なしと判定した場合は終了する。READMEでは、最大反復回数、起動パターン、終了パターン、修正済み判定パターン、レビュー用プロンプトを設定できると説明されている。

## 目的・背景

- READMEは、エージェントが見落とすエッジケースや誤字、エラーハンドリング不足などを再レビューで確認する用途を説明している。レビューを人が繰り返し依頼する手間を自動化する設計。README記載の検出効果は作者による説明で、独立した実測結果は確認していない。

## 依存関係

- READMEではPi coding agent向け拡張として案内されている。追加の依存パッケージや対応バージョンについて、提供されたREADME範囲では確認できない。

## 実行条件

- READMEに記載された導入方法は `pi install npm:pi-review-loop`。導入後はPiを再起動して拡張を読み込む。自動起動は既定で無効で、`/review-auto on` または `~/.pi/agent/settings.json` の `reviewerLoop.autoTrigger` で有効化できる。READMEの提供範囲では対応OSや必要ランタイムの記載を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-review-loop` を実行する。
2. Piを再起動する。
3. `/review-start` でレビューを開始する。状態確認は `/review-status`、早期終了は `/review-exit`、反復上限の変更は `/review-max 5`。

## 変更履歴

- 2026-12-27: 初回登録
