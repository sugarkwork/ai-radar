---
name: "Permafrost Engine"
genre: "other"
url: "https://github.com/eduard-permyakov/permafrost-engine"
repo: "eduard-permyakov/permafrost-engine"
license: "GPL-3.0"
stars: 2777
language: "C"
created: "2017-12-30"
updated: "2026-12-19"
forks: 123
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 370510
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順を掲載しています。実機での動作、実用性、再現性は独立に確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122630833181798904"]
fetched_at: "2026-12-22T20:21:35.025298+00:00"
---

# Permafrost Engine

## 出来ること

- 公式READMEによると、Permafrost EngineはC製のOpenGL 3.3対応RTSゲームエンジンです。Python 2.7によるスクリプティング、マップ／シーンエディター、陸・水上・航空ユニットの経路探索、動的障害物への対応、編隊移動、GPUによる群衆シミュレーションを備えます。Pythonで定義した状態を含むエンジンセッションの保存・復元にも対応すると説明されています。

## 目的・背景

- READMEでは、古典的なRTSの要素に現代的なアイデアを取り入れたエンジンと説明されています。開発元のゲームEVERGLORYがエンジンのショーケースで、デモにはゲームプレイ用スクリプトが含まれ、学習や変更に利用できるとREADMEに記載されています。

## 依存関係

- README記載の依存関係はSDL2 2.30.0、GLEW 2.3.1、Python 2.7.17、openal-soft 1.21.1、mi-malloc 2.2.3、およびstb_image、stb_image_resize、khash、nuklearのヘッダーです。Pythonは標準モジュールの一部と縮小版stdlibを含む構成とされています。

## 実行条件

- READMEはLinuxおよびWindowsに対応するとしています。Linuxでは依存ライブラリをビルドしてからエンジンをビルドする手順が示されています。Windowsではmingw-w64を使う手順にPLAT=WINDOWSを指定する方法が記載され、Linux上でのクロスコンパイルとMSYS2を使ったWindows上でのビルドに言及しています。Visual Studio 2022のソリューションファイルも提供されるとの記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxの場合、公式READMEの手順は次のとおりです。1) `git clone https://github.com/eduard-permyakov/permafrost-engine.git` 2) `cd permafrost-engine` 3) `make deps` 4) `make pf`。デモ起動は`make run`、エディター起動は`make run_editor`です。README記載の手順であり、実行結果は独立に確認していません。

## 変更履歴

- 2026-12-22: 初回登録
