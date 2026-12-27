---
name: "CSGRS"
genre: "other"
url: "https://github.com/timschmidt/csgrs"
repo: "timschmidt/csgrs"
stars: 275
forks: 36
open_issues: 6
size_kb: 243885
language: "Rust"
created: "2025-01-05"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124858003685773791"]
fetched_at: "2026-12-27T12:52:12.371781+00:00"
---

# CSGRS

## 出来ること

- OpenSCAD風の語彙でプリミティブ、ブーリアン演算、変換、押し出し、回転体、スイープ、ロフトを使ったモデリングを行えます。曲線とソリッドの表現を扱い、CAD形式との交換にも対応します。STEP交換はREADMEが宣言するマッピング範囲内でexactと説明されています。

## 目的・背景

- Hypercurve、Hypermeshなどの依存クレートが持つネイティブなジオメトリ型を組み合わせ、モデル記述、曲線とソリッド間の変換、ファイル形式との接続を行うモデリング言語として説明されています。別のジオメトリカーネルを導入しない方針です。

## 依存関係

- READMEではHypercurveが曲線・パス・塗りつぶし領域、Hypermeshが三角形メッシュ・ソリッドブーリアン・トポロジー情報、Hypertriが三角形分割、Hyperphysicsが物理特性解析を担当すると説明されています。HyperBRepは境界表現形状とトポロジー、HyperBRep IOはPart 21構文とSTEP交換を担当します。

## 実行条件

- READMEのクイックスタート例はcsgrs 0.23.0 APIを対象とし、Rust 1.95以上が必要です。例の実行には`curve`と`stl-io`機能が必要で、`cargo run --example basic`によりカレントディレクトリへ`drilled_cube.stl`を書き出すと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustを用意し、プロジェクトで`cargo add csgrs`を実行します。ソースチェックアウトから例を動かす場合は、ルートで`cargo run --example basic`を実行します。README掲載コードはstrictセッションを作り、立方体から押し出した開口部を差し引き、確実性ラベルをassertした後、バイナリSTLを書き出します。READMEは、この確実性assertがSTLへの最終投影の忠実度を保証するものではないと明記しています。

## 変更履歴

- 2026-12-27: 初回登録
