---
name: "Kuzu"
genre: "rag"
url: "https://github.com/kuzudb/kuzu"
repo: "kuzudb/kuzu"
license: "MIT"
stars: 4026
language: "C++"
created: "2020-09-26"
updated: "2025-10-10"
forks: 530
open_issues: 329
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 317136
archived: true
flags: ["unverified"]
risk_notes: "READMEはプロジェクトをアーカイブ中と明記している。既存リリースはコード変更なしで引き続き利用可能との記述がある一方、拡張機能の提供条件は版によって異なる。記載された機能・手順の実用性は独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136725449552359687"]
fetched_at: "2026-12-26T15:13:39.288136+00:00"
---

# Kuzu

## 出来ること

- READMEでは、Kuzuを組み込み型グラフデータベースと説明している。プロパティグラフとCypher、全文検索・ベクトルインデックス、列指向ディスクストレージ、トランザクション、WebAssemblyバインディングなどを機能として挙げている。これらはREADMEに記載された機能説明で、独立した性能検証ではない。

## 目的・背景

- 大規模データの複雑な分析ワークロードを扱い、クエリ速度とスケーラビリティを目指すグラフデータベースとして説明されている。README冒頭ではプロジェクトをアーカイブ中と告知している。

## 依存関係

- READMEは、拡張機能を使うには事前のインストールが必要と説明している。v0.11.3ではalgo、fts、json、vectorの4拡張が事前インストール済み。それ以外の拡張やv0.11.3より前の版では、ローカル拡張サーバーの設定が必要と記載されている。

## 実行条件

- READMEは組み込み・サーバーレスの利用形態とWebAssemblyバインディングを挙げている。対応OS、具体的な実行環境、依存パッケージの一覧は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の拡張サーバー手順では、NGINXベースのイメージを取得して起動し、CypherのINSTALLコマンドにFROM句を付けて拡張をインストールする。例示URLは添付READMEで非公開URLに置き換わっているため、そのまま実行できる接続先は確認できない。

## 変更履歴

- 2026-12-26: 初回登録
