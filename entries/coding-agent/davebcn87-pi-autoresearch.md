---
name: "pi-autoresearch"
genre: "coding-agent"
url: "https://github.com/davebcn87/pi-autoresearch"
repo: "davebcn87/pi-autoresearch"
license: "MIT"
stars: 8597
language: "JavaScript"
created: "2026-03-11"
updated: "2026-12-04"
forks: 488
open_issues: 23
commits_30d: 64
commit_cadence: "daily"
commits_90d: 69
size_kb: 5450
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136718747243078143"]
fetched_at: "2026-12-26T21:48:04.086150+00:00"
---

# pi-autoresearch

## 出来ること

- Pi Coding Agent向け拡張として、ベンチマークとチェックを実行し、指標を読み取って改善を保持し、回帰時は最後に保持したコードへ戻す自律最適化ループを提供するとREADMEに記載されています。実験ログはPiのセッションツリーに保存され、条件により保持時にコードを自動コミットします。

## 目的・背景

- READMEでは、最適化対象の案を試し、測定し、効果があれば保持し、なければ破棄して繰り返すPi用拡張と説明されています。テスト速度、バンドルサイズ、LLM学習、ビルド時間、Lighthouseスコアなどを対象例として挙げています。

## 依存関係

- READMEに記載された利用対象はPi Coding Agentです。具体的な追加依存パッケージの一覧は、提示されたREADME本文の範囲では確認できません。

## 実行条件

- README記載の導入方法は `pi install npm:pi-autoresearch`、または `pi -e npm:pi-autoresearch` でのセッション限定読み込みです。Pi内で `/autoresearch optimize unit test runtime, monitor correctness` のようにループを開始します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-autoresearch` を実行。
2. `pi` を起動。
3. Pi内で `/autoresearch optimize unit test runtime, monitor correctness` のように、最適化対象と監視内容を指定して開始。

## 変更履歴

- 2026-12-26: 初回登録
