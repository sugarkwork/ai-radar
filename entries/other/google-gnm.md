---
name: "GNM"
genre: "other"
url: "https://github.com/google/GNM"
repo: "google/GNM"
stars: 4040
forks: 377
open_issues: 64
size_kb: 380078
language: "Python"
created: "2026-03-23"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 87
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/EeAkkzdtv/status/2134529877860618656"]
fetched_at: "2026-12-20T21:15:08.164450+00:00"
---

# GNM

## 出来ること

- GNM Headは頭部・顔の3D形状を個人差、表情、頭部姿勢ごとに制御する統計モデル。眼球、歯、舌も含む。GNM PredictionはRGB画像や単眼動画から表情を持つGNM Headメッシュを推定・最適化する。

## 目的・背景

- コンピュータビジョン、CG、生成AIで使う人体の形状・外観の表現を目的とする。投稿で挙げられた虚拟試着や商用キャラクター制作の完成済み機能はREADMEでは確認できない。

## 依存関係

- HeadはNumPy、JAX、PyTorch、TensorFlowのバックエンドに対応。PredictionのレンダリングにはMitsubaとDr.Jitを使用。CPUバックエンドにはLLVMが必要。動画例ではmediapyとPATH上のffmpegを使用。Kaggleからのチェックポイント取得には任意でkagglehubを導入する。

## 実行条件

- Python 3.12以上。READMEでは3.12と3.13をテスト済みとする。LinuxではLLVM 15以上、macOSではHomebrew LLVM、Windowsではlibllvm-c19またはLLVMのインストール方法を案内。NVIDIA CUDA GPUを使う場合はRenderDevice.GPUを指定できる。ライセンスはApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 仮想環境を作成する。例 `mamba create -n gnm python=3.12`、`mamba activate gnm`。
2. 利用OSに合わせてLLVMと、動画例を使う場合はffmpegを準備する。Windowsでは `mamba install -n gnm -c conda-forge libllvm-c19`。
3. `git clone https://github.com/google/gnm.git`、`cd gnm`、`pip install -e ".[all]"` を実行する。個別導入は各パッケージのREADMEを参照。

## 変更履歴

- 2026-12-20: 初回登録
