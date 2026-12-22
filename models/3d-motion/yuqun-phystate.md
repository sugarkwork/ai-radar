---
name: "PhyState"
genre: "3d-motion"
url: "https://huggingface.co/yuqun/PhyState"
model: "yuqun/PhyState"
license: "other"
downloads: 0
likes: 0
created: "2026-12-08"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "性能・再現性は独立確認していない。READMEによれば、速度・衝突の出力はロボット実験ではデータ不足のため有効化されていない。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134091350299574573"]
fetched_at: "2026-12-22T23:25:49Z"
---

# PhyState

## 出来ること

- RGB画像・動画から将来の3D点軌跡を予測し、点の速度や衝突情報をデコードする研究用world model。公式READMEでは、Kubricモデルによる動画デモとDROIDロボットデータ向けモデルを案内している。README掲載のロボット評価では速度・衝突予測は有効化されていない。

## 目的・背景

- 著者らは、現在のシーン認識に適した表現が将来予測にも適するとは限らず、RGB再構成より4D情報による学習が予測に有効だったと報告している。DROID比較およびロープ操作実験の性能は著者らの報告であり、ここで独立再現した結果ではない。

## 収録ファイル

- 公式READMEによると、各チェックポイントにはtokenizer.pt、dynamics.pt、rgb_decoder.ptが含まれる。RGB decoderを読み込まずに4D出力を使う方法もREADMEに記載されている。

## 実行条件

- Python 3.11以上、bfloat16対応CUDA GPUが必要。READMEではNVIDIA H200、PyTorch 2.7.1、CUDA 12.8でテストしたと記載。デモにはPATH上のffmpegも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順例：`git clone https://github.com/yuqunw/PhyState && cd PhyState`、PyTorch 2.7.1/CUDA 12.8をインストールし、`pip install -e ".[demo,eval]"`を実行。続けて`huggingface-cli download yuqun/PhyState --local-dir checkpoints`でチェックポイントを取得し、`python demo/run_video.py --ckpt checkpoints/kubric --video demo/example_box_bottle.mp4 --crop-x0 280 --pad-first 1 --out outputs/example`で例を実行する。READMEはKubricモデルが最初の6フレームから次の18フレームを予測し、短い固定視点の卓上剛体物体動画に適すると述べる。

## 変更履歴

- 2026-12-22: 初回登録
