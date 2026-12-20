---
name: "OpenVDB"
genre: "3d-motion"
url: "https://github.com/AcademySoftwareFoundation/openvdb"
repo: "AcademySoftwareFoundation/openvdb"
license: "Apache-2.0"
stars: 3600
language: "C++"
created: "2013-04-12"
updated: "2026-12-18"
forks: 817
open_issues: 286
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 100
size_kb: 129342
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xKense1/status/2134300535754805653"]
fetched_at: "2026-12-20T07:28:01.754155+00:00"
---

# OpenVDB

## 出来ること

- OpenVDBは、3次元グリッド上に離散化された疎なボリュームデータを効率的に保存・操作するための階層データ構造とツール群を含むC++ライブラリです。READMEは、映画制作で一般的なボリューム処理向けにDreamWorks Animationが開発したと説明しています。

## 目的・背景

- READMEによると、このGitHubリポジトリは開発中の最新版を置く場所であり、production releasesよりテストが少なく、安定性が低い場合があります。安定性が必要な用途ではリリース版も確認してください。

## 依存関係

- READMEのコアライブラリ向け例では、Linuxでlibtbb-dev、macOSでHomebrew経由のtbbを導入します。Windows例ではzlibとtbbをvcpkgで導入します。Pythonモジュール、OpenVDB AX、NanoVDB、実行ファイルなどは追加依存関係が必要になる場合があります。

## 実行条件

- READMEのWindows例は64bitシステム・ライブラリでのみテスト済みと記載されています。WindowsではVisual StudioとCMakeが必要で、依存関係の導入にvcpkgを使う方法も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのコアライブラリ向け例：Linuxでは`apt-get install -y libtbb-dev`、macOSでは`brew install tbb`を実行し、公式リポジトリをcloneして`mkdir build && cd build`、`cmake ..`、`make -j4 && make install`を実行します。WindowsではREADME記載のvcpkgコマンドでzlibとtbbを導入し、vcpkg toolchainを指定してCMake構成後、`cmake --build . --parallel 4 --config Release --target install`を実行します。

## 変更履歴

- 2026-12-20: 初回登録
