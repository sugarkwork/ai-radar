---
name: "MDA: Modeling Depth Ambiguity for Flying-Point-Free Depth Estimation"
genre: "other"
url: "https://github.com/biansy000/MDA"
repo: "biansy000/MDA"
stars: 135
forks: 7
open_issues: 5
size_kb: 10953
language: "Python"
created: "2026-06-02"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136634958177579280"]
fetched_at: "2026-12-26T15:51:50.685805+00:00"
---

# MDA: Modeling Depth Ambiguity for Flying-Point-Free Depth Estimation

## 出来ること

- 画素ごとに複数の深度仮説と確率を予測する混合密度表現を使った深度推定。READMEではDA3とVGGTのバックボーンに対応すると説明されている。画像・画像フォルダー・動画を入力するデモがあり、推論後に点群ビューアを起動できる。

## 目的・背景

- READMEによると、前景と背景の境界画素を単一の深度値で表すと、両面の中間に深度が置かれて「flying point」が生じる。MDAは複数の深度候補から選択する方式で、この問題を抑えることを目的としている。

## 依存関係

- コアの推論にはPyTorchを含むコアパッケージをインストールする。学習・評価にはHydra、Lightning等の追加ライブラリが必要。動画入力からフレームを抽出するREADME記載のデモ手順ではffmpegがPATH上に必要。

## 実行条件

- READMEの例はPython 3.10、PyTorch 2.7.1、torchvision 0.22.1、torchaudio 2.7.1。チェックポイントはHugging Face Hubから取得して所定のディレクトリに置く手順。高速推論は環境変数MDA_ACCEL=1で有効化する。README記載の速度値は単一L40Sでの作者報告で、入力により1.6～4.7倍。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従いPython 3.10のconda環境を作成し、利用するCUDAに合わせてPyTorchを導入、`pip install -e .`でコアパッケージをインストールする。Hugging Face Hubから推奨チェックポイント`DA3_MOG_Sky_normalL.ckpt`を`checkpoints/MDA/`へ取得し、`python demo.py <画像・画像フォルダー・動画>`を実行する。高速推論では先頭に`MDA_ACCEL=1`を付ける。

## 変更履歴

- 2026-12-26: 初回登録
