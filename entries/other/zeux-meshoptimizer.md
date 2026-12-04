---
name: "meshoptimizer"
genre: "other"
url: "https://github.com/zeux/meshoptimizer"
repo: "zeux/meshoptimizer"
license: "MIT"
stars: 8980
language: "C++"
created: "2016-09-09"
updated: "2026-11-29"
forks: 776
open_issues: 6
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 100
size_kb: 7406
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/flxrnc/status/2120237588594217105"]
fetched_at: "2026-11-30T07:43:53.761020+00:00"
---

# meshoptimizer

## 出来ること

- GPUで描画する三角形メッシュ向けに、頂点・インデックスデータを最適化するアルゴリズムを提供する。メッシュの複雑さや保存容量を減らすアルゴリズムも含む。READMEでは、頂点の重複除去、頂点キャッシュ最適化、任意のオーバードロー最適化、頂点フェッチ最適化、頂点量子化、インデックスフィルタリング、任意のシャドウ用インデックス化をパイプライン例として挙げている。

## 目的・背景

- GPUパイプラインの各段階の効率は、与える頂点・インデックスデータに左右されるため、それらを最適化するアルゴリズムを提供する。

## 依存関係

- C/C++インターフェースを提供し、C/C++またはFFI経由で利用できる。Rustからはmeshopt crateを使うようREADMEに記載がある。CMakeでビルドするか、必要なソースファイルを既存のビルドシステムに追加できる。

## 実行条件

- ライブラリ本体はC++ソースとC互換ヘッダーで構成される。READMEによれば、ソースは主要なコンパイラーで、警告や特別なコンパイルオプションなしでビルドできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の取得例は `git clone -b v1.3 https://github.com/zeux/meshoptimizer.git`。利用時は `src/meshoptimizer.h` をインクルードし、CMakeでビルドするか、利用するアルゴリズムのソースファイルをプロジェクトのビルドに追加する。メッシュ最適化はREADME記載の順序に従って処理する。

## 変更履歴

- 2026-12-04: 初回登録
