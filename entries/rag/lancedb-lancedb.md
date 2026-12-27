---
name: "LanceDB"
genre: "rag"
url: "https://github.com/lancedb/lancedb"
repo: "lancedb/lancedb"
license: "Apache-2.0"
stars: 12151
language: "Rust"
created: "2023-02-28"
updated: "2026-12-27"
forks: 1321
open_issues: 753
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 91252
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136840207328506265"]
fetched_at: "2026-12-27T03:25:51.422443+00:00"
---

# LanceDB

## 出来ること

- 画像・動画・音声・テキスト・埋め込みとメタデータをバージョン管理されたテーブルに格納し、ベクトル検索、全文検索、ハイブリッド検索をSQLフィルターと組み合わせられるとREADMEに記載されています。

## 目的・背景

- Lance形式を基盤に、データの特徴量追加、検索、キュレーション、学習用データのストリーミングを同じテーブル上で行うマルチモーダルデータ基盤として紹介されています。

## 依存関係

- READMEのQuickstartではPythonパッケージとして `lancedb`、`pandas`、`torch` をインストールします。

## 実行条件

- READMEはEmbedded版について、アプリケーション内で動作し、ローカルディスクまたはオブジェクトストレージにデータを置けると説明しています。Python、TypeScript、RustのSDKとREST APIへの案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart例では `pip install lancedb pandas torch` の後、`lancedb.connect("./lancedb-quickstart")` で接続してテーブルを作成し、`tbl.search(query_embedding).where("aspect_ratio >= 1").limit(2)` で検索します。

## 変更履歴

- 2026-12-27: 初回登録
