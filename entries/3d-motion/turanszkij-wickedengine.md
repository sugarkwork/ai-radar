---
name: "Wicked Engine"
genre: "3d-motion"
url: "https://github.com/turanszkij/WickedEngine"
repo: "turanszkij/WickedEngine"
stars: 7511
forks: 834
open_issues: 121
size_kb: 1065802
language: "C++"
created: "2015-06-20"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 56
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2122887266117038357"]
fetched_at: "2026-12-23T10:45:21.369608+00:00"
---

# Wicked Engine

## 出来ること

- C++のグラフィックス基盤、単独の3Dエディター、Luaスクリプト環境として利用できる。READMEにはシーンの読み込み・統合、描画経路の切り替え、音声再生、入力処理の例がある。

## 目的・背景

- 3Dアプリケーションの開発、エディターでの作業、グラフィックス技術の学習に使うオープンソースエンジン。

## 依存関係

- LinuxではCMake 3.7以降、C++17対応のg++、SDL2が必要と記載されている。WindowsではVisual StudioまたはCMake、macOS/iOSではXcodeを使用する。

## 実行条件

- READMEの対応プラットフォームはWindows、Linux、macOS、iOS、Xbox Series X|S、PlayStation 5。コンソール向けビルドには非公開の拡張ファイルが必要。元投稿にあるモデル形式のインポート対応は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsではリポジトリを取得し、Visual StudioでWickedEngine.slnを開いてF5を押す。CMakeを使う場合は `cmake -B build`、`cmake --build build --config Release` を順に実行する。LinuxではREADME記載の依存関係を用意し、buildディレクトリ内で `cmake .. -DCMAKE_BUILD_TYPE=Release`、`make` を実行する。

## 変更履歴

- 2026-12-23: 初回登録
