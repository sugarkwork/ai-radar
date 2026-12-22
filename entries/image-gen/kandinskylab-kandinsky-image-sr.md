---
name: "Kandinsky ImageSR 2.0"
genre: "image-gen"
url: "https://github.com/kandinskylab/kandinsky-image-sr"
repo: "kandinskylab/kandinsky-image-sr"
stars: 418
forks: 31
open_issues: 3
size_kb: 2798
language: "Python"
created: "2026-11-25"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 30
commits_90d: 30
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134793231904968964"]
fetched_at: "2026-12-21T11:58:30.397775+00:00"
---

# Kandinsky ImageSR 2.0

## 出来ること

- 画像の等倍補正（×1）と×2・×4の超解像。Flashは2Bの1ステップ・プロンプト不要モデルで、Creativityを0〜8（既定4）で調整できる。TAEF1使用時は質感や色が変わる場合がある。細かな文字や質感は生成されることがある。

## 目的・背景

- Diffusers対応の画像超解像推論パイプライン。READMEのH100 80GB測定では、1024²→4096²で従来4Bが7.98秒、Flash 2Bが4.58秒、Flash＋TAEF1が0.88秒。最後の構成は従来4B＋FLUX VAE比9.02倍と報告されている。ウォームアップ後3回の中央値で、モデル読み込みとPNG書き出しは除外。

## 依存関係

- PyTorch、Diffusers 0.41以上。高速なBF16近傍attentionにはPyTorch・CUDAに対応するNATTENを使用できる。未導入時はPyTorchの近傍attentionを使用する。

## 実行条件

- Flashは単一デバイスを使用。DiTコンパイルは無効、attentionはnativeを指定する。READMEでは旧世代CUDA GPU（RTX 2060など）でFP16へ自動切替すると説明。直接パイプラインを読み込む場合はdtype=torch.float16を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CUDAに合うPyTorchを導入後、pip install git+https://github.com/kandinskylab/kandinsky-image-sr.git を実行。リポジトリをcloneしてそのディレクトリから python scripts/run_inference.py --input input.png --output output.png --model kandinskylab/Kandinsky-ImageSR-2.0-Flash --upscale-factor 4 --creativity 4 を実行する。ComfyUIではManagerでKandinsky ImageSR 2.0を検索して導入し、再起動後に対応ワークフローを開く。

## 変更履歴

- 2026-12-22: 初回登録
