---
name: "OpenShanshui"
genre: "3d-motion"
url: "https://github.com/flowith-ai/OpenShanshui"
repo: "flowith-ai/OpenShanshui"
license: "MIT"
stars: 38
language: "Python"
created: "2026-12-11"
updated: "2026-12-11"
forks: 7
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 166147
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tetumemo/status/2131898159689507043"]
fetched_at: "2026-12-27T06:42:55.837399+00:00"
---

# OpenShanshui

## 出来ること

- 山水画風の映像・シーンをコードで制作できます。READMEの構成では、Blender Pythonが570枚の絵画カードを3D空間に配置し、カメラ経路と4種類の画風の広がりを設定してCyclesでレンダリングします。付属のthree.js例ではブラウザー上で飛行経路を再生し、W/A/S/Dで自由飛行できます。JSON形式のレイアウトも提供されます。

## 目的・背景

- 作者は、短編『Ink, Then Mountains』の制作に使ったシーンスクリプト、コンポジター、絵画素材、レイアウトデータ、ブラウザー版をまとめたキットとして説明しています。READMEでは、映像の各フレームをAI動画モデルで生成せず、Nano Banana 3の絵画素材をBlenderとPythonで処理したと述べています。

## 依存関係

- レンダリングにはBlender 5.3、Python 3とnumpy・opencv-python・pillow、ffmpegが必要とREADMEに記載されています。GPU指定としてMETAL、OPTIX、CUDA、CPUが示されています。

## 実行条件

- README記載の例では、`./render.sh 960 24 METAL`でプレビューをレンダリングし、`./render.sh 2560 64 OPTIX`で高解像度出力を行います。`render.sh`は幅、サンプル数、レンダラー、開始・終了フレームを受け取り、停止後に続きからレンダリングできると説明されています。ブラウザー例はリポジトリの例ページをHTTPサーバーで配信して開く手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてディレクトリへ移動し、Blender 5.3と記載の依存ソフトを用意します。`./render.sh 960 24 METAL`を実行するとプレビューをレンダリングできます。単一フレームのレンダリング例は`VER=A blender -b -P flight.py -- peaks frames 960 24 300 METAL`です。

## 変更履歴

- 2026-12-27: 初回登録
