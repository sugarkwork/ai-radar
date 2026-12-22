---
name: "FaceSwap"
genre: "image-gen"
url: "https://github.com/deepfakes/faceswap"
repo: "deepfakes/faceswap"
stars: 57656
forks: 13395
open_issues: 30
size_kb: 205378
language: "Python"
created: "2017-12-19"
updated: "2026-08-05"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bkdgiffug/status/2122323803430936630"]
fetched_at: "2026-12-22T01:40:43.877674+00:00"
---

# FaceSwap

## 出来ること

- 公式READMEは、画像と動画の顔を認識して置き換えるツールと説明しています。処理の流れは、素材を集め、顔を抽出し、抽出した顔でモデルを学習し、そのモデルで変換する構成です。

## 目的・背景

- READMEのマニフェストでは、AI技術を学び、実験するためのツールとして開発していると説明しています。開発者は、同意のない顔交換や不適切・違法・非倫理的な用途に使わないよう明記しています。

## 依存関係

- READMEによると、最高の性能を得るにはCUDA対応の比較的新しいGPUが必要です。Linuxでは多くのAMD GPUをROCm経由で利用できるとしています。具体的な依存パッケージやバージョンは、このREADME本文には記載されていません。

## 実行条件

- Pythonプログラムで、Windows、Linux、macOSに対応するとREADMEに記載されています。詳細なインストール条件はINSTALL.mdを参照するよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セットアップフォルダーで順に実行します。顔抽出は `python faceswap.py extract`、学習は `python faceswap.py train`、変換は `python faceswap.py convert` です。GUIは `python faceswap.py gui` で起動できます。動画用変換ツールは `python tools.py effmpeg -h` で案内されています。各コマンドには `-h` / `--help` オプションがあります。READMEに記載された手順であり、ここでは実機での動作を確認していません。

## 変更履歴

- 2026-12-22: 初回登録
