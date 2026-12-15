---
name: "foil"
genre: "3d-motion"
url: "https://github.com/codepawl/foil"
repo: "codepawl/foil"
license: "MIT"
stars: 199
language: "Rust"
created: "2026-12-07"
updated: "2026-12-11"
forks: 20
open_issues: 1
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 4236
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明、使用手順、比較値は作者による記述。動作と実用性は独立に確認していない。READMEのベンチマークは12メッシュでの結果とされるが、検証条件や再現性は未確認。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/dextune/status/2132279410849894599"]
fetched_at: "2026-12-15T03:34:08.643383+00:00"
---

# foil

## 出来ること

- 3DメッシュをUVアトラスに展開するRust製ツール。READMEによると、三角形だけのメッシュ、非多様体エッジ、ピンチ頂点を含むメッシュを扱い、エッジの切れ目を選んでチャートを平坦化し、正方形のテクスチャ領域にパッキングする。指定したシームを保持し、同じ位置にある頂点を結合する。ポリゴンIDを三角形ごとに渡せば、ポリゴン内部を切らずに扱える。提供形態はライブラリ、CLI、JavaScript依存のないWebAssemblyモジュール。これらの機能説明は作者のREADME記述。

## 目的・背景

- メッシュのUVアトラス生成を目的とし、隠れやすい位置や折れ目にシームを置き、伸びを抑えてチャートを詰める設計と説明されている。README掲載のxatlas 0.0.11との比較値は、作者が同じ12メッシュで実行したとする報告であり、独立検証済みの結果ではない。

## 依存関係

- READMEの記載では、Rust workspaceをビルドする。WebAssemblyのビルドにはRustの`wasm32-unknown-unknown`ターゲットを追加する。ベンチマークにはPython依存関係を`uv sync`で導入する手順がある。

## 実行条件

- CLIは`cargo build --release`でビルドし、`./target/release/foil --input mesh.obj --output out.obj`で実行する手順。WebAssemblyは`cargo build --release -p foil-wasm --target wasm32-unknown-unknown`でビルドし、README記載のJavaScript loaderを使ってNodeまたはブラウザーから呼び出す。READMEにはNodeのテスト実行例もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIの場合、1) `cargo build --release`、2) `./target/release/foil --input mesh.obj --output out.obj`を実行する。出力OBJにパック済みテクスチャ座標を書き込むとREADMEに記載。設定は`--margin-px`（既定4）、`--res`（既定1024）、`--sd-limit`（既定4.2）、`--no-weld`、`--stats`。

## 変更履歴

- 2026-12-15: 初回登録
