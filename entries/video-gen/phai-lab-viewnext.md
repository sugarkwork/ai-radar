---
name: "ViewNeXt"
genre: "video-gen"
url: "https://github.com/phai-lab/ViewNext"
repo: "phai-lab/ViewNext"
license: "Apache-2.0"
stars: 147
language: "Python"
created: "2026-11-16"
updated: "2026-12-05"
forks: 5
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 145205
archived: false
flags: ["unverified"]
risk_notes: "6ステップ生成の速度・品質やベンチマーク結果はREADMEに記載された著者報告で、独立した実測としては確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130626012795068801"]
fetched_at: "2026-12-28T13:44:53.849715+00:00"
---

# ViewNeXt

## 出来ること

- 1枚以上のカメラ姿勢付き画像を入力し、指定したカメラ姿勢ごとの画像、またはカメラ軌跡に沿った動画を生成する。画像モードは1回につき最大21視点を指定できる。動画モードは軌跡をフレーム単位で生成し、長い軌跡はクリップに分割する。

## 目的・背景

- 新規視点合成の研究実装。READMEによると、論文モデルと6ステップ蒸留モデルの推論コード・重みが公開されている。

## 依存関係

- READMEの導入手順ではPython 3.10以降、PyTorch 2.10.0、torchvision 0.25.0、torchaudio 2.10.0を指定し、CUDA 12.8向けのPyTorchホイールを使用する。追加依存は`pip install -e '.[sift]'`で導入する。基盤モデルMiniMax-H3とViewNeXtアダプターの重みも必要。

## 実行条件

- README記載の条件はLinux、Python 3.10以降、NVIDIA GPU。768 pxでピークGPUメモリは約74 GiB（6ステップ用アダプターでは約76 GiB）、基盤モデルのディスク容量は約150 GBと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのGetting Startedに従い、リポジトリをcloneして仮想環境を作成し、指定のPyTorchと`.[sift]`をインストールする。MiniMax-H3とViewNeXtの重みを取得し、入力画像・カメラ情報を含むscene JSONと説明文を用意して、`python -m inference generate --mode image`または`--mode video`を実行する。独自シーンでは画像を歪み補正し、各画像のカメラ姿勢と内部パラメーターを指定する。

## 変更履歴

- 2026-12-28: 初回登録
