---
name: "PixelMatte"
genre: "image-gen"
url: "https://github.com/White-YC/pixelmatte"
repo: "White-YC/pixelmatte"
license: "Apache-2.0"
stars: 196
language: "Python"
created: "2026-11-25"
updated: "2026-11-28"
forks: 8
open_issues: 2
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 26890
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134212161098441115"]
fetched_at: "2026-12-22T09:44:57.856618+00:00"
---

# PixelMatte

## 出来ること

- 画像と同じサイズのトライマップからアルファマットを予測する。READMEによると、pixel-space diffusion transformerで1回のネットワーク評価を行い、VAEを使わず、LayerShiftと高解像度で細部を補正するHigh-Pass Refinerを備える。トライマップは単一チャンネルで、0が背景、255が前景、中間値（通常128）が未知領域。出力マットは入力画像と同じサイズで、トライマップで前景・背景とされた画素はそれぞれ1・0を保つ。

## 目的・背景

- READMEは、高忠実度の画像マッティングを目的として説明し、公式の推論・評価コードを提供するとしている。学習コードは未公開のリリース計画。

## 依存関係

- READMEのインストール手順は `pip install -r requirements.txt`。モデルチェックポイントは初回利用時にコードがダウンロードする。

## 実行条件

- READMEでのテスト環境はPython 3.12、PyTorch 2.10、CUDA 12.8。bfloat16で推論し、HiDream-8Bで2048×2048入力時は約18 GB、PRX-7Bで1024×1024入力時は約16 GBのGPUメモリが必要と記載。HiDream-8Bはネットワーク入力の短辺2048、PRX-7Bは短辺1024。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `pip install -r requirements.txt` の後、`python infer.py --model WhiteYC/PixelMatte --subfolder HiDream-8B --image photo.jpg --trimap trimap.png --output alpha.png` を実行。Python APIでは `PixelMattePipeline.from_pretrained("WhiteYC/PixelMatte", subfolder="HiDream-8B")` で読み込み、`pipe(Image.open("photo.jpg"), Image.open("trimap.png"))` を呼ぶ。

## 変更履歴

- 2026-12-22: 初回登録
