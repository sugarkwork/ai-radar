---
name: "VoxelCore"
genre: "other"
url: "https://github.com/MihailRis/voxelcore"
repo: "MihailRis/voxelcore"
license: "MPL-2.0"
stars: 1519
language: "C++"
created: "2021-04-25"
updated: "2026-12-19"
forks: 134
open_issues: 66
commits_30d: 54
commit_cadence: "daily"
commits_90d: 100
size_kb: 49027
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/dextune/status/2122140093225808259"]
fetched_at: "2026-12-20T07:32:40.155121+00:00"
---

# VoxelCore

## 出来ること

- VoxelCoreは、OpenGLを使ったボクセルゲーム向けC++エンジン。公式READMEはLinux、macOS、Windowsでのビルドと、Dockerを使ったビルド・起動方法を案内している。

## 目的・背景

- ボクセルゲームを作るためのエンジンとしてREADMEに紹介されている。

## 依存関係

- READMEの記載では、Linuxはディストリビューションに応じたGLFW、GLEW、GLM、PNG、Vorbis、OpenAL、LuaJIT、curl、freetype、OpenSSL等の開発ライブラリが必要。macOSはHomebrewでGLFW、GLEW、GLM、libpng、libvorbis、Lua/LuaJIT、libcurl、OpenAL、freetypeを導入する手順。Windowsのビルド要件はvcpkg、CMake、Git、C++ツール付きVisual Studio。Docker利用時はDocker Engineが必要。

## 実行条件

- READMEには各OS向けのビルド手順がある。LinuxでDockerコンテナからGUIを起動する例はX11転送を使用し、Windowsの例はVcXsrvを使用する。以下の手順は公式README掲載内容で、実機での動作や再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux/macOSでは依存ライブラリを導入し、`git clone --recursive https://github.com/MihailRis/VoxelCore.git`、`cd VoxelCore`、`mkdir build && cd build`、`cmake -DCMAKE_BUILD_TYPE=Release ..`、`cmake --build . --parallel`の順に実行する。Dockerではリポジトリのルートで`docker build -t voxel-engine .`を実行してイメージを作り、README記載の`docker run`コマンドでビルドできる。GUI起動コマンドとOS別の追加設定は公式READMEを参照。

## 変更履歴

- 2026-12-20: 初回登録
