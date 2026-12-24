---
name: "Unvanquished"
genre: "other"
url: "https://github.com/Unvanquished/Unvanquished"
repo: "Unvanquished/Unvanquished"
license: "unknown"
stars: 1136
language: "C++"
created: "2011-09-30"
updated: "2026-12-21"
forks: 190
open_issues: 675
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 30
size_kb: 211208
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスはunknown。README末尾は入力資料で途中までのため、ライセンスや利用条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123053618953678922"]
fetched_at: "2026-12-24T04:35:38.683819+00:00"
---

# Unvanquished

## 出来ること

- 建築要素を含むアリーナゲーム「Unvanquished」のゲームロジックのソースコードを取得し、変更への貢献や独自ゲームロジックを使うMODの作成に利用できる。ゲームをプレイするためのビルド済みダウンロードは別途案内されている。

## 目的・背景

- READMEによると、このリポジトリはゲームロジックのソースコードを収録する。ゲームの実行やサーバー運用だけなら、Daemonエンジンのビルドとゲームアセットのダウンロードが必要で、このリポジトリのビルドは必須ではない。

## 依存関係

- ビルド時の必須依存として zlib、libgmp、libnettle、libcurl、SDL3、GLEW、libpng、libjpeg 8以上、libwebp 0.2.0以上、OpenAL、libogg、libvorbis、libopus、libopusfile が記載されている。任意依存は Freetype、Lua、ncurses。FreetypeとLuaは利用できない場合サブモジュールを使うとREADMEにある。

## 実行条件

- ビルドには git、cmake、Python 2以上、python-yaml、python-jinja、C++14コンパイラが必要。READMEが積極的にサポートするとするコンパイラは gcc 9以上、clang 11以上、Visual Studio 2019以上。OS別の手順としてVisual Studio、Linux/macOS、MSYS2、LinuxからWindowsへのクロスコンパイルを掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サブモジュールを含めて取得する場合は `git clone --recurse-submodules https://github.com/Unvanquished/Unvanquished.git`。Linux/macOSではリポジトリ内で `mkdir build; cd build`、`cmake ..`、`make -j4` の順に実行する。アセットがなければREADME記載のダウンロードページまたは `./download-paks build/pkg` で取得する。

## 変更履歴

- 2026-12-24: 初回登録
