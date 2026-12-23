---
name: "pi-spec-mode"
genre: "coding-agent"
url: "https://github.com/psychobarge/pi-spec-mode"
flags: ["unverified"]
risk_notes: "READMEによる仕様説明。実用・再現性は未確認。仕様間の矛盾検出はモデルへの指示に依存し、見落とす場合がある。yolo有効時はツール制限が解除される。"
repo: "psychobarge/pi-spec-mode"
stars: 8
forks: 2
open_issues: 2
size_kb: 183
language: "TypeScript"
created: "2026-11-09"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 97
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122947972052771227"]
fetched_at: "2026-12-23T22:23:31.809892+00:00"
---

# pi-spec-mode

## 出来ること

- Pi内で仕様書を作成し、対話で合意、既存仕様や実装との整合性を検証できる。合意済み仕様は plan mode に引き渡せる。実装済み仕様はコードと照合し、草案・合意済み仕様は他の仕様と照合する。

## 目的・背景

- 機能の振る舞いを実装前に明文化し、仕様とコードのずれを管理する。仕様書は機能の内容と振る舞いを記述し、コードの設計は記述しない。

## 依存関係

- Pi拡張。`/spec implement` の利用には `@narumitw/pi-plan-mode` が必要。その他の機能は同拡張なしで利用できる。

## 実行条件

- Node.js 22.19以上。通常の仕様モードでは読み取り専用のシェル操作と仕様フォルダー内のMarkdown書き込みに制限される。`yolo` は既定で false。有効にすると任意のツール・コマンド・場所への書き込みが許可される。プロジェクト単位の設定は信頼済みプロジェクトのみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-spec-mode` で導入する。
2. `/spec start` または `/spec <request>` で仕様作成を開始する。
3. 質問に回答し、完成時に Agree を選ぶ。後から `/spec agree` でも合意できる。
4. `/spec verify` で整合性を確認する。
5. plan mode を別途導入した場合、`/spec implement <spec>` で引き渡す。

## 変更履歴

- 2026-12-23: 初回登録
