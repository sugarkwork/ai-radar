---
name: "Pi Maestro"
genre: "coding-agent"
url: "https://github.com/emilioSp/pi-maestro"
repo: "emilioSp/pi-maestro"
license: "AGPL-3.0"
stars: 63
language: "TypeScript"
created: "2026-09-18"
updated: "2026-12-21"
forks: 3
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 100
size_kb: 9436
archived: false
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2138168389990334577"]
fetched_at: "2026-12-31T12:32:00.930461+00:00"
---

# Pi Maestro

## 出来ること

- Pi用拡張として、変更仕様と受け入れ基準を作成し、仕様作成だけで終了するか、承認した仕様に基づいて実装まで進める。実装後はverifierによる基準ごとの独立確認、simplifierによる振る舞いを変えない整理、scorerによる評価を個別に有効化できる。scorerの評価は正しさの証明ではない。

## 目的・背景

- 変更ごとに仕様と受け入れ基準を先に定め、役割ごとに作業を分ける。各agentは自分の成果を承認せず、判断と最終コードレビューはownerが行う。

## 依存関係

- Node.js 26以降、Pi 1.5.0以降、および有効にするagent用モデルへのアクセス。

## 実行条件

- プロジェクトディレクトリからPiを起動し、`/maestro`で有効化する。初回はagentモデルとthinking levelを選ぶガイド付き設定が開き、選択は`.pi/maestro.json`に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@emiliosp/pi-maestro`でインストール。2. 対象プロジェクトで`pi`を起動し、`/maestro`を実行。3. 「New spec」を選び、変更内容を説明。4. 仕様、受け入れ基準、具体例を確認し、承認を求められたら`GREEN FLAG`と返信。5. 実装を有効にした場合はエスカレーションや検証結果を確認し、Maestroの要約と最終コードをレビューする。

## 変更履歴

- 2026-12-31: 初回登録
