---
name: "River"
genre: "other"
url: "https://github.com/riverqueue/river"
repo: "riverqueue/river"
stars: 6043
forks: 220
open_issues: 67
size_kb: 11262
language: "Go"
created: "2023-11-08"
updated: "2026-12-25"
archived: false
license: "MPL-2.0"
commits_30d: 12
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136169284992970858"]
fetched_at: "2026-12-25T05:23:44.514636+00:00"
---

# River

## 出来ること

- READMEによると、PostgreSQLまたはSQLiteを利用するジョブキュー。自動再試行、スケジュール実行、ユニークジョブ、複数キュー、Web UIを備える。Goの例ではJobArgsとWorkerを定義し、InsertTxでトランザクション内にジョブを投入できる。

## 目的・背景

- アプリケーションのデータ更新とジョブ投入を同じトランザクションにまとめる設計。READMEではコミットまでジョブが処理対象に見えず、ロールバック時には取り消されると説明している。

## 依存関係

- READMEのGo例ではRiverのクライアント、riverpgxv5ドライバー、データベース接続プールを使用する。

## 実行条件

- Goの例ではDB接続プールとドライバーを用意し、キュー設定を指定してクライアントを起動する。Insert-onlyクライアントは起動・停止が不要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. JobArgsのKindメソッドとWorkerのWorkメソッドを実装する。2. NewWorkersとAddWorkerで登録する。3. NewClientでDBドライバーとキュー設定を指定し、Startを呼ぶ。4. InsertTxにトランザクションとジョブ引数を渡す。5. 終了時はStartに渡したコンテキストをキャンセルするかStopを呼ぶ。

## 変更履歴

- 2026-12-25: 初回登録
