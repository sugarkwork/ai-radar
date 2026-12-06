---
name: "CodecOPSD"
genre: "video-gen"
url: "https://github.com/Kiteretsu77/CodecOPSD"
repo: "Kiteretsu77/CodecOPSD"
license: "unknown"
stars: 68
language: "Python"
created: "2026-11-22"
updated: "2026-12-05"
forks: 1
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 30
size_kb: 81799
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるComfyUIの2ノード置換、RTX別の実行時間、Sol-Attn対応は添付READMEの確認できた範囲で裏付けを確認できない。性能値は投稿者の報告であり独立実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/superfang119/status/2129267036069282154"]
fetched_at: "2026-12-06T05:35:48.840862+00:00"
---

# CodecOPSD

## 出来ること

- 動画生成や画像生成で参照素材を条件として使う際、動画コーデックによる冗長な条件トークンの削減と、保持したトークンを使ったLoRA蒸留を行う手法。READMEはMiniMax-H3 Ref2VAで平均70%の条件トークンを削減し、画質をほぼ維持しながらdenoisingが1.9倍、条件数の多い場合は最大8.4倍高速と説明している。またMiniMax-H3-Imageで参照トークンを65%削減し、denoisingが2倍高速と記載。これらはREADME記載の評価であり、独立実測ではない。

## 目的・背景

- 参照画像・動画などをシーケンスに追加すると計算量が増大する問題に対し、動画コーデックで冗長な条件トークンを除き、教師モデルの全条件トークンを使ったオンポリシー自己蒸留で学生LoRAを学習する。

## 依存関係

- README記載のインストール手順ではPython 3.12、PyTorch 2.8、diffusers 0.43、transformers 5.14.1を使用し、[app] extrasでGradioを追加する。transformers 5.14.1とimageio-ffmpeg 0.7.0は固定指定。

## 実行条件

- 基本環境はLinux x86_64、Python 3.12、NVIDIA GPU 80GB以上（全モデルをGPUに載せる場合は141GB以上）。12～32GB GPUとCPUメモリ64GBの構成向け最適化についてもREADMEに案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本導入手順：`git clone https://github.com/Kiteretsu77/CodecOPSD.git && cd CodecOPSD`、`conda create -n codecopsd python=3.12 -y && conda activate codecopsd`、`pip install -e ".[app]"`。モデルは初回利用時にダウンロードされる。

## 変更履歴

- 2026-12-06: 初回登録
