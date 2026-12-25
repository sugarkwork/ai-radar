---
name: "BRL-CAD"
genre: "other"
url: "https://github.com/BRL-CAD/brlcad"
flags: ["unverified"]
risk_notes: "投稿にあるSTEP・OpenSCADの入出力、NMGレイトレーシングの高速化、LGPLの具体的な適用範囲は添付READMEでは確認できない。ライセンス詳細はCOPYINGを参照する必要がある。 GitHub APIでライセンスを確認できていません。"
repo: "BRL-CAD/brlcad"
stars: 1061
forks: 257
open_issues: 96
size_kb: 621193
language: "Tcl"
created: "2021-03-18"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133338910323601454"]
fetched_at: "2026-12-25T09:02:22.693271+00:00"
---

# BRL-CAD

## 出来ること

- 3Dソリッド形状の編集、CSGの和・積・差による形状構成、レイトレーシングによる描画と幾何解析。NURBS、NMG、ポリゴンメッシュなどの形状表現を扱う。

## 目的・背景

- BRL-CAD 7.46.0のREADMEは、機械部品や建築の設計・解析、CG教育などの用途を挙げている。形状スクリプト用インターフェースと幾何表現・解析ライブラリも含む。

## 依存関係

- ソースビルドには新しいCMakeとコンパイラを推奨。個別の構成オプションはINSTALLを参照。

## 実行条件

- READMEではLinux、Windows、macOS、BSD、Solarisなどを対象環境として挙げる。ソースビルドには最低3GBのディスク容量を推奨している。OS別の資料はdoc/README.*にある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースアーカイブを展開し、buildディレクトリを作成して移動する。READMEの例では `cmake .. -DBRLCAD_ENABLE_STRICT=OFF -DCMAKE_BUILD_TYPE=Release`、`make -j4`、`make install` の順に実行する。ビルド後は `make benchmark` で基本機能を確認でき、成功時には「CORRECT」と性能概要が表示されるとREADMEは説明している。

## 変更履歴

- 2026-12-25: 初回登録
