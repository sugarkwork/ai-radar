---
name: "GIM: Learning Generalizable Image Matcher From Internet Videos"
genre: "3d-motion"
url: "https://github.com/xuelunshen/gim"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。READMEのデモ手順では重みの取得先が明示されているのはgim_romaとgim_dkmのみ。OS全般の対応条件は不明。"
repo: "xuelunshen/gim"
stars: 917
forks: 63
open_issues: 8
size_kb: 378288
language: "Python"
created: "2024-02-15"
updated: "2025-08-03"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2134046045772685355"]
fetched_at: "2026-12-23T09:09:05.245476+00:00"
---

# GIM: Learning Generalizable Image Matcher From Internet Videos

## 出来ること

- 画像ペアの対応点を推定し、対応点の可視化画像とホモグラフィによる投影画像を出力するデモを提供。READMEにはgim_roma、gim_dkm、gim_loftr、gim_lightglueの実行例がある。動画フレーム間の対応点を伝播・可視化する手順も掲載されている。

## 目的・背景

- 著者はインターネット動画から得られる対応点を利用し、画像マッチャーの汎化を目指している。READMEによると、動画前処理では3D再構成なしでフレーム間の画素対応を得る。汎化性能の独立評価は未確認。

## 依存関係

- 基本環境はenvironment.yamlを使用する。動画前処理にはsemantic-segmentationのdecoder_epoch_20.pthとyt-dlpが必要とされる。VideoReaderエラー時の別環境にはPyTorch、torchvision、CUDA Toolkitなどの指定バージョンが記載されている。

## 実行条件

- READMEはConda環境とモデル重みの配置を指定。動画前処理にはシェルスクリプトを使用し、入力動画は編集・トランジション・特殊効果のないものを指定している。Ubuntu向けのyt-dlp導入例がある。GPUやメモリの最低要件は取得済みREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのデモ手順に従う。
```bash
git clone https://github.com/xuelunshen/gim.git
cd gim
conda create -f environment.yaml
conda activate gim
```
READMEのGoogle DriveまたはOneDriveリンクからgim_romaの重みを取得し、weightsに配置する。
```bash
python demo.py --model gim_roma
```
READMEではassets/demoのa1.pngとa2.pngを処理し、a1_a2_match.pngとa1_a2_warp.pngを出力すると説明している。

## 変更履歴

- 2026-12-23: 初回登録
