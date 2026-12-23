---
name: "Delaunay32"
genre: "other"
url: "https://github.com/morishuz/delaunay32"
repo: "morishuz/delaunay32"
license: "MIT"
stars: 198
language: "C++"
created: "2026-07-26"
updated: "2026-12-13"
forks: 8
open_issues: 0
commits_30d: 28
commit_cadence: "daily"
commits_90d: 28
size_kb: 1794
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135379415895056728"]
fetched_at: "2026-12-23T03:14:24.213452+00:00"
---

# Delaunay32

## 出来ること

- 符号付き32-bit整数座標の2D点群を三角形分割するC++17ライブラリ。制約線分や穴を含むポリゴン領域を扱い、出力三角形には元入力のインデックスが含まれる。READMEは整数入力に対するexact predicates、逐次・共有メモリ並列実行、決定的出力を機能として説明している。浮動小数点入力は別途quantize()で整数へ変換する。

## 目的・背景

- 正確な整数述語を使う2D Delaunay三角形分割を、逐次または並列で実行するライブラリ。README掲載の性能比較は、Apple M1・8コア・16 GB RAMで100万個の一意な制約なし整数点を測定した著者提示の結果であり、独立実測ではない。

## 依存関係

- READMEにはバンドルされたサードパーティソース依存関係はないと記載。ビルドにはCMakeを使用する。

## 実行条件

- C++17ライブラリ。READMEはCMakeによるビルドとCMakeターゲットdelaunay32::delaunay32へのリンク例を掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、CMakeで構成してビルドする: `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release`、`cmake --build build --parallel`。C++側では`<delaunay32/delaunay.hpp>`をincludeし、`Triangulator`にoptionsとpointsを設定して`triangulate()`を呼び出す。

## 変更履歴

- 2026-12-23: 初回登録
