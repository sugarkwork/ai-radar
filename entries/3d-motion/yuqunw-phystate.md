---
name: "PhyState"
genre: "3d-motion"
url: "https://github.com/yuqunw/PhyState"
flags: ["unverified"]
risk_notes: "RGBデコーダーには非商用利用制限がある。チェックポイントごとにライセンスが異なる。 GitHub APIでライセンスを確認できていません。"
repo: "yuqunw/PhyState"
stars: 4
forks: 0
open_issues: 0
size_kb: 1777
language: "Python"
created: "2026-12-07"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2135218016493437132"]
fetched_at: "2026-12-22T13:41:15.604013+00:00"
---

# PhyState

## 出来ること

- READMEによると、RGB動画から将来の4D潜在状態を予測し、3D軌跡、速度、可視性、衝突情報を取得できる。予測結果を動画やHTMLの4Dビューアーで確認できる。Kubricの例では最初の6フレームから次の18フレームを予測する。

## 目的・背景

- Stability AIとUIUCの研究者による物理情報を取り込んだ世界モデル。Kubricモデルはカメラ運動を条件とし、DROIDモデルはグリッパーの運動を条件とする。著者によれば、実写デモは固定視点の剛体を撮影した短い卓上動画に適している。

## 依存関係

- PyTorch、torchvision、モデルのチェックポイントが必要。READMEのインストール手順ではdemo、evalの追加依存関係を導入する。デモにはPATH上のffmpegも必要。

## 実行条件

- Python 3.11以上、bfloat16対応CUDA GPU。README記載の試験環境はNVIDIA H200、PyTorch 2.7.1、CUDA 12.8。コードとdynamics.ptはStability AI Community License。年商100万米ドル超の商用利用にはEnterprise Licenseが必要。tokenizer.ptはDINOv3 License、rgb_decoder.ptはCC BY-NC 4.0。4D出力とDROID評価ではRGBデコーダーを省略できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、リポジトリを取得して依存関係とモデルを導入する。
```bash
git clone https://github.com/yuqunw/PhyState && cd PhyState
pip install torch==2.7.1 torchvision==0.22.1 --index-url https://download.pytorch.org/whl/cu128
pip install -e ".[demo,eval]"
huggingface-cli download yuqun/PhyState --local-dir checkpoints
python demo/run_video.py --ckpt checkpoints/kubric --video demo/example_box_bottle.mp4 --crop-x0 280 --pad-first 1 --out outputs/example
```
READMEでは出力先に比較動画とHTMLビューアーが生成されると説明している。

## 変更履歴

- 2026-12-22: 初回登録
