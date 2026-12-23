---
name: "Anime Train"
genre: "3d-motion"
url: "https://github.com/noircpu/anime-train"
repo: "noircpu/anime-train"
license: "MIT"
stars: 48
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
forks: 8
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 90590
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/tetumemo/status/2135737730177056996"]
fetched_at: "2026-12-23T18:59:20.667836+00:00"
---

# Anime Train

## 出来ること

- 鎌倉の踏切を舞台にしたアニメ映像向けのBlenderシーンを開き、カメラの切り替えを確認できます。READMEによると、シーンは1,866オブジェクト、5カメラで、仕上げ処理 `src/finish.py` が各フレームに線画などを加えます。

## 目的・背景

- 作者は、踏切・列車・海・船を一つのBlenderシーンとして制作したと説明しています。READMEではGPT-6.3 Astraが作者のメモをもとにVoyager上でPythonコードを書いたとされています。これはREADMEに記された作者の説明です。

## 依存関係

- README記載のレンダリング手順ではPythonの `numpy`、`opencv-python`、`OpenEXR`、`Pillow` が必要です。

## 実行条件

- README記載では、Linux、PATH上のBlender 5.2、NVIDIA RTXカードが必要です。作者はスクリプトをLinuxのクラウドマシンで実行し、他の環境では試していないと説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の1フレーム描画手順：リポジトリのフォルダから `mkdir out && cp src/*.py out/ && cp scene/Crossing.blend out/ && cd out` を実行し、続けて `python3 render_set.py Test 200 1 96` を実行します。READMEでは出力先を `Frames/0200.png` と説明し、末尾の2つの数値はGPU数とサンプル数としています。シーンファイルはREADME記載のReleasesから取得します。

## 変更履歴

- 2026-12-23: 初回登録
