---
name: "EscherNet"
genre: "image-gen"
url: "https://github.com/kxhit/EscherNet"
repo: "kxhit/EscherNet"
license: "unknown"
stars: 382
language: "Python"
created: "2024-01-30"
updated: "2024-09-10"
forks: 23
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 39746
archived: false
flags: ["unverified"]
risk_notes: "実機での動作および手順の再現性は未確認です。READMEにはGradio DemoがTODOと記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135291753850957994"]
fetched_at: "2026-12-22T17:05:07.691203+00:00"
---

# EscherNet

## 出来ること

- 複数の参照ビューとカメラ姿勢から、新しいカメラ位置のビューを生成するマルチビュー条件付き拡散モデルです。公式READMEは、カメラ変換の相対制御にcamera positional encoding（CaPE）を用いると説明しています。

## 目的・背景

- 視点合成において、任意個数の参照ビューとターゲットビュー間のカメラ変換を制御できる生成モデルを提供します。これはREADMEに記載されたモデルの設計目的です。

## 依存関係

- 環境定義はリポジトリの `environment.yml` を使用します。学習例ではAccelerate、Stable Diffusion v1.5の事前学習モデル、Objaverse Renderingデータを指定しています。README記載の内容であり、依存関係の実機確認はしていません。

## 実行条件

- READMEの学習設定例は8基のA100 GPUとbf16を指定しています。デモは `bash eval_eschernet.sh` で実行する手順が掲載されています。実行環境の要件全体や再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `conda env create -f environment.yml -n eschernet`、`conda activate eschernet` の後、`bash eval_eschernet.sh` を実行します。READMEでは、1、2、3、5、10個の参照ビューからランダムにサンプルした25個の新規ビューを生成するデモとして説明されています。

## 変更履歴

- 2026-12-22: 初回登録
