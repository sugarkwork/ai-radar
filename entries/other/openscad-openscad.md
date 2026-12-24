---
name: "OpenSCAD"
genre: "other"
url: "https://github.com/openscad/openscad"
repo: "openscad/openscad"
license: "unknown"
language: "C++"
created: "2010-11-03"
updated: "2026-12-22"
forks: 1792
open_issues: 851
commits_30d: 92
commit_cadence: "daily"
commits_90d: 100
size_kb: 85376
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べるClaude連携、惑星歯車、応力シミュレーション、5軸CNC、G-code生成は、添付READMEでは確認できない。ライセンスの名称・版もREADMEに記載がない。 GitHub APIでライセンスを確認できていません。"
stars: 10985
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/everyonebpup/status/2135761279956447303"]
fetched_at: "2026-12-24T03:32:26.185188+00:00"
---

# OpenSCAD

## 出来ること

- OpenSCADは、スクリプトからソリッド3D CADオブジェクトを作成するソフトウェア。CSG演算と2D輪郭の押し出しに対応し、DXFを読み込んで押し出しに使えるほか、STLとOFFの読み書きに対応するとREADMEに記載されています。

## 目的・背景

- READMEでは、芸術的なモデリングよりCADに重点を置き、機械部品のようなモデルや、パラメータで定義・変更する設計を想定しています。対話型モデラーではなく、オブジェクトを記述したスクリプトを読み込んで3Dモデルをレンダリングする方式です。

## 依存関係

- ソースからビルドする場合、README記載の主な要件はC++17対応コンパイラ、CMake、Qt、QScintilla2、CGAL、GMP、MPFR、Boost、OpenCSG、GLEW、Eigen、glib2、fontconfig、freetype2、harfbuzz、libzip、Bison、Flex、pkg-config、double-conversionです。テストにはPython 3、Ghostscript、Catch2も必要とされています。

## 実行条件

- READMEによるとLinux/UNIX、Windows、macOS向けに提供されています。ソースビルド手順はOSごとに異なり、Windows版は通常Linuxからクロスコンパイルすると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、左側のコード欄に `cylinder(h = 30, r = 8);` と入力し、F5でレンダリングします。複数形状を `union()` でまとめ、`translate([0, 0, 40])` で球をZ軸方向へ移動する例も掲載されています。

## 変更履歴

- 2026-12-24: 初回登録
