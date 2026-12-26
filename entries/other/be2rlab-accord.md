---
name: "ACCORD"
genre: "other"
url: "https://github.com/be2rlab/ACCORD"
repo: "be2rlab/ACCORD"
license: "GPL-3.0"
stars: 109
language: "Python"
created: "2026-11-04"
updated: "2026-12-17"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 8765
archived: false
flags: ["unverified"]
risk_notes: "unverified。README記載の手順・機能は独立実測していないため、実用性と再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124057734064529430"]
fetched_at: "2026-12-26T10:58:20.350515+00:00"
---

# ACCORD

## 出来ること

- READMEによると、カメラ1台とIMUからオンラインで密なメートル尺度の3Dマップを生成し、ループ閉じ込みを利用できます。OpenVINSでカメラ軌跡を追跡し、Depth Anything 3でキーフレーム窓の深度を推定。追跡フィルターの点で尺度を合わせたサブマップをポーズグラフに配置し、エクスポート時にサブマップ間の重なりも補正します。結果の表示、PLY形式のマップ出力、スコア計算のコマンドもREADMEにあります。

## 目的・背景

- READMEでは、単眼カメラの深度推定をIMU由来のメートル尺度に結び付け、複数のサブマップを統合する構成を説明しています。レーザースキャン付きデータセットでは参照マップに対するスコア計算を行う手順も掲載されています。

## 依存関係

- README記載のセットアップはLinux、Docker、NVIDIA Container Toolkit、NVIDIA GPU、約30 GBのディスク容量、ホスト側のgit・make・Python 3を必要とします。セットアップでOpenVINS、そのPythonバインディング、Depth Anything 3の重み、XFeatを含むイメージを構築します。DA3-Giantは24 GB、DA3-Baseは6 GBのGPUメモリが目安と記載されています。

## 実行条件

- READMEのQuick startは、`git clone --recursive https://github.com/be2rlab/ACCORD.git`、`make setup`、`make euroc SEQS=V1_01_easy`、`./accord run V1_01_easy --viz`の順です。LinuxとNVIDIA GPUが必要です。READMEにはEuRoC、TUM-VI、ORI、Hilti-Oxford、Oxford Spires、スマートフォン、RealSense、独自カメラ＋IMUのデータ入力例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをrecursive cloneし、`make setup`で環境を準備します。例として`make euroc SEQS=V1_01_easy`でデータを取得し、`./accord run V1_01_easy --viz`で実行・表示します。READMEには`./accord view runs/V1_01_easy`で結果を開く例と、`./accord map runs/V1_01_easy --no-correction --out runs/V1_01_easy/map_fused.ply`でPLYを書き出す例もあります。

## 変更履歴

- 2026-12-26: 初回登録
