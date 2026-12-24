---
name: "Ferret"
genre: "other"
url: "https://github.com/MontFerret/ferret"
repo: "MontFerret/ferret"
license: "Apache-2.0"
stars: 6025
language: "Go"
created: "2018-08-23"
updated: "2026-12-23"
forks: 332
open_issues: 120
commits_30d: 40
commit_cadence: "daily"
commits_90d: 53
size_kb: 89113
archived: false
flags: ["unverified"]
risk_notes: "READMEによると対象ブランチのFerret v2はalphaで、APIや言語機能が変更される可能性がある。安定版v1とは区別が必要。大規模クローリング向けの性能や実運用上の効果はREADMEから確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136005204013175209"]
fetched_at: "2026-12-24T17:22:45.440692+00:00"
---

# Ferret

## 出来ること

- 構造化データの照会、変換、同期、自動化を行う宣言型の組み込み言語とGoランタイム。ブラウザー、API、データベース、ドキュメント、独自データソースを共通のクエリモデルで扱い、ホスト側から公開する機能や外部操作を制御できる。

## 目的・背景

- 汎用スクリプト言語ではなく、データ処理を中心にしつつ、宣言的な変換だけでは表現できない自動化にオーケストレーションと制約付きの可変状態を加える設計。

## 依存関係

- READMEの新規プロジェクト向け例はGoアプリケーションから `github.com/MontFerret/ferret/v2` を利用する。追加の依存要件はREADMEから確認できない。

## 実行条件

- Goアプリケーションへランタイムを埋め込み、エンジン作成、クエリのコンパイル、セッション作成、実行、出力の収集または消費の順に利用する。README記載のv2はalpha。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `go get github.com/MontFerret/ferret/v2@latest` で導入し、Goコードで `ferret.New()`、`eng.Compile(...)`、`plan.NewSession(...)`、`session.Run(...)` を呼ぶ。出力は `Collect` または `Consume` で終端処理し、エンジン、プラン、セッション、出力のライフサイクルに従って閉じる。

## 変更履歴

- 2026-12-24: 初回登録
