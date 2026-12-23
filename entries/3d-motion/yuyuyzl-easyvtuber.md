---
name: "EasyVtuber"
genre: "3d-motion"
url: "https://github.com/yuyuyzl/EasyVtuber"
repo: "yuyuyzl/EasyVtuber"
stars: 3112
forks: 275
open_issues: 5
size_kb: 106041
language: "Python"
created: "2022-04-23"
updated: "2026-02-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135675028217938007"]
fetched_at: "2026-12-23T10:24:30.289422+00:00"
---

# EasyVtuber

## 出来ること

- 静止画像と姿勢情報からVTuberの画像を生成する。iFacialMocap、OpenSeeFace、OpenCV、マウス・音声入力を選択できる。OBSへの出力はSpout2による透明通道付き出力や仮想カメラを利用できるとREADMEは説明する。

## 目的・背景

- 2Dキャラクター画像を顔の動きや音量に合わせて動かし、配信に利用する。READMEによるとTalking Head Anime系モデルを基盤とし、RIFE補間や超解像を選択できる。補間には遅延が生じ、超解像はGPU負荷を増やすと作者は説明している。

## 依存関係

- 開発用の手動構築ではPython 3.10、Conda環境、requirements.txt、サブモジュール、data/modelsのモデルが指定される。NVIDIA向け手順ではTensorRT-RTX 1.3、CUDA 12.9系、PyCUDAを使用する。AMD・Intel向けにはDirectMLの記載がある。Spout2出力にはOBS用プラグインを別途導入する。

## 実行条件

- 作者はWindows 10/11でテストしたと記載。GPUを使用し、iFacialMocapの場合は対応iPhoneと通常は同一LANが必要。独自画像は512×512の32bit PNG（Alpha付き）としてdata/imagesに配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの整合パッケージ配布リンクから取得して展開する。
2. 透明出力を使う場合はOBSの版に合うSpout2プラグインを導入する。
3. `01A.启动器.bat` または `01B.启动器（调试输出）.bat` を起動する。
4. 入力方式と画像を選び、性能設定を調整する。
5. Spout2を使う場合はOBSでSpout2キャプチャを追加し、合成モードをプリマルチプライドAlphaにする。

## 変更履歴

- 2026-12-23: 初回登録
