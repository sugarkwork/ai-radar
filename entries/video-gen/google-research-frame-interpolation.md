---
name: "FILM"
genre: "video-gen"
url: "https://github.com/google-research/frame-interpolation"
flags: ["unverified"]
risk_notes: "実機動作と補間品質は未検証。リポジトリはアーカイブ済み。"
repo: "google-research/frame-interpolation"
stars: 3156
forks: 333
open_issues: 7
size_kb: 27595
language: "Python"
created: "2022-01-12"
updated: "2024-08-10"
archived: true
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:53:36.302460+00:00"
---

# FILM

## 出来ること

- 近接した2枚の画像から中間フレームを生成する。連続画像の補間と動画出力にも対応する。READMEによる説明で、品質の独立評価は未実施。

## 目的・背景

- 写真間の動きを補間し、スローモーション映像を作るためのTensorFlow 2実装。マルチスケール特徴抽出器を使用する。

## 依存関係

- READMEではrequirements.txt、ffmpeg、事前学習済みTF2 SavedModelを使用。Dockerを使わないNVIDIA GPU環境の構成例はAnaconda Python 3.9、CUDA 11.2.1、cuDNN 8.1.0。

## 実行条件

- 入力画像とモデルの保存先が必要。連続補間では画像を自然順で正しく並ぶ名前にする。Windows向け手順はWINDOWS_INSTALLATION.mdへのリンクがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。リポジトリをcloneし、依存関係とffmpegを導入する。Google Driveから事前学習済みモデルを取得し、保存先を指定して実行する。

```bash
git clone https://github.com/google-research/frame-interpolation
cd frame-interpolation
pip3 install -r requirements.txt
sudo apt-get install -y ffmpeg
```

`<pretrained_models>`をモデル保存先に置換する。

```bash
python3 -m eval.interpolator_test --frame1 photos/one.png --frame2 photos/two.png --model_path <pretrained_models>/film_net/Style/saved_model --output_frame photos/output_middle.png
```

READMEによれば中間画像を指定先に保存する。動画出力には`eval.interpolator_cli`の`--output_video`を使用する。

## 変更履歴

- 2026-12-23: 初回登録
