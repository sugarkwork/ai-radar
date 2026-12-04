---
name: "MitCad"
genre: "other"
url: "https://github.com/mitcad/Mitcad"
repo: "mitcad/Mitcad"
stars: 528
forks: 45
open_issues: 144
size_kb: 83098
language: "Rust"
created: "2026-10-04"
updated: "2026-11-29"
archived: false
license: "MIT"
commits_30d: 40
commits_90d: 84
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120154517081923849"]
fetched_at: "2026-11-29T13:16:41.483128+00:00"
---

# MitCad

## 出来ること

- Windows、Linux、macOS向けのパラメトリックなデスクトップCAD。寸法や拘束を使ったスケッチ、履歴に沿ったフィーチャー編集、パラメーター式に対応するとREADMEは説明している。FreeCAD、.f3d、SolidCraft、.iptなどの履歴付き読み込みや、STEP、IGES、BRep、STL、OBJ、DXF、3MFの入出力にも対応すると記載。3Dプリンター用にBambu Studio、OrcaSlicer、PrusaSlicer、UltiMaker Curaへボディを送れるとしている。

## 目的・背景

- 作者は、使いやすく、多くの形式を読み込み、Linuxでも動くCADアプリケーションを目指して開発を始めたと説明している。READMEによるとMITライセンスで利用・改変・共有できる。開発中で、直接モデリングや一部のロフト組み合わせには既知の不足がある。

## 依存関係

- ビルド構成はC++17、Qt 6 Widgets、Open CASCADE Technology、Rustで、CMakeとNinjaを使用。Rust cratesのビルドにCorrosion、C++との連携にCXXを使う。

## 実行条件

- README記載の対応環境はWindows、Linux、Apple Silicon搭載Mac（macOS 14.4以降）。WindowsはOpenGL 2.1以上、macOSはOpenGL 4.1 coreが必要。Linuxのビルド要件はGCC 13以降またはClang、CMake 3.25以降、Ninja、Rust、vcpkg、Qt 6.8以降。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用者向けのインストール・使用手順はREADMEからリンクされたユーザーガイドを参照。ビルドする場合、LinuxではUbuntu 24.04向けセットアップスクリプトを実行後、`cmake --preset dev`、`cmake --build --preset dev`、`ctest --preset dev`を実行する。初回の依存ライブラリ構築には約30分かかるとREADMEに記載。

## 変更履歴

- 2026-12-04: 初回登録
