---
name: "VOVR"
genre: "video-gen"
url: "https://github.com/PolyU-VCLab/VOVR"
repo: "PolyU-VCLab/VOVR"
license: "MIT"
stars: 56
language: "Python"
created: "2026-12-17"
updated: "2026-12-25"
forks: 0
open_issues: 1
commits_30d: 43
commit_cadence: "daily"
commits_90d: 43
size_kb: 42113
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・画質に関する説明は著者の記述で、独立した実機検証は未確認。READMEでは学習コードは未公開とされている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Machinedelusion/status/2136509023272800592"]
fetched_at: "2026-12-25T22:55:14.662168+00:00"
---

# VOVR

## 出来ること

- 低品質動画を視覚情報のみで1ステップ復元する動画超解像ツール。README記載の推論では、VOVR-Fastを使った4倍超解像、より大きなVAEデコーダーを使う設定、論文再現用の設定が示されている。画質・速度の説明は著者によるもので、独立実測ではない。

## 目的・背景

- 双方向動画オートエンコーダーで時間方向の過去・未来の文脈を扱い、構造潜在表現、DINOv2の意味特徴、オプティカルフロー由来の動き情報を利用する復元指向DiTを採用。READMEによれば、学習は事前学習済みテキスト画像・テキスト動画拡散バックボーンに依存せず視覚データのみで行う。

## 依存関係

- READMEの指定はPython 3.10、PyTorch 2.4.0、torchvision 0.19.0（CUDA 12.1用wheel）、xformers 0.0.27.post2、av、numpy、pillow、timm、einops、opencv-python、pyyaml、tqdm、diffusers、accelerate、pyiqa。重み取得にはhuggingface_hubも使用する。

## 実行条件

- READMEの導入手順はconda環境とCUDA 12.1用PyTorch wheelを指定。推論は動画ファイル、動画ディレクトリ、または動画ごとのPNGフレームフォルダーを入力にできると記載。必要なGPU性能・VRAM、各OSでの対応状況はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、README記載の依存パッケージを導入。`hf download VCLab-PolyU/VOVR --include "release/*" --local-dir weights` で推奨重みを取得し、`python inference.py --input input.mp4 --output_dir results/ --scale 4` を実行する。READMEはVOVR-Fastを自分の動画向けに推奨している。

## 変更履歴

- 2026-12-25: 初回登録
