---
name: "pgvector"
genre: "rag"
url: "https://github.com/pgvector/pgvector"
repo: "pgvector/pgvector"
license: "unknown"
flags: ["unverified"]
risk_notes: "添付READMEにはライセンス名の記載がなく、ライセンス条件は確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 24138
forks: 1449
open_issues: 16
size_kb: 2656
language: "C"
created: "2021-04-20"
updated: "2026-12-26"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/0xclayo/status/2125586628018053493"]
fetched_at: "2026-12-29T00:45:24.267449+00:00"
---

# pgvector

## 出来ること

- PostgreSQLにベクトルを保存し、完全近傍検索または近似近傍検索を実行できる。L2、内積、コサイン、L1、Hamming、Jaccard距離に対応し、HNSWとIVFFlatの索引を利用できる。

## 目的・背景

- ベクトルを他のデータと同じPostgreSQL内に保存し、PostgreSQLの機能と組み合わせて検索するための拡張機能。

## 依存関係

- PostgreSQL拡張として動作する。README記載のLinux・Mac向けビルド手順はPostgreSQL 15以降が対象。

## 実行条件

- Linux・Macではソースを取得してmakeとmake installでビルド・導入する方法が記載されている。WindowsではVisual StudioのC++サポートとx64 Native Tools Command Promptを使い、nmakeでビルドする手順が記載されている。Dockerや各種パッケージ経由の導入方法も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- データベースでCREATE EXTENSION vector;を実行し、vector型の列を作成してベクトルを挿入する。例: CREATE TABLE items (id bigserial PRIMARY KEY, embedding vector(3));。近傍検索はSELECT * FROM items ORDER BY embedding <-> '[3,1,2]' LIMIT 5;の形で実行できる。

## 変更履歴

- 2026-12-29: 初回登録
