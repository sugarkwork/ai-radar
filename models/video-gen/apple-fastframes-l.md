---
name: "FastFrames-L"
genre: "video-gen"
url: "https://huggingface.co/apple/FastFrames-L"
model: "apple/FastFrames-L"
license: "apple-amlr"
downloads: 0
likes: 448
created: "2026-11-16"
updated: "2026-11-20"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/_akhaliq/status/2122824565185503427"]
fetched_at: "2026-12-23T08:35:24Z"
---

# FastFrames-L

## 出来ること

- Appleのモデルカードによると、14Bの自己回帰型・2ステップ動画拡散モデル。テキストから480p動画を生成する。公式推論ガイドは8基のB200 GPUで45ms/ステップ、1基で158ms/ステップと報告。1ステップは潜在フレーム1枚に対応し、RGBフレーム4枚を生成する。計測値はコンポーネントの時間の合計で、テキスト符号化、ホスト転送、表示を含まない。他のGPU構成での速度は保証されない。

## 目的・背景

- 対話的な動画生成の遅延削減を目的とする。公式READMEではWan2.1-14Bを2ステップの因果モデルに蒸留し、画素デコーダーとKV refinementネットワークを学習したと説明している。

## 収録ファイル

- 公式インストールガイドによると、fastframes-l/にはdit.safetensors、kv_refiner.safetensors、pixel_decoder.safetensorsを収録。学習用の中間チェックポイントも別フォルダで公開されている。

## 実行条件

- 公式手順はLinux x86-64、NVIDIA GPU、CUDA 12.8対応ドライバーを指定。uvでPython 3.10、PyTorch 2.9.1、CUDA 12.8の環境を構成する。生成にはWan2.1-T2V-14Bのテキストエンコーダーとトークナイザーも必要。モデルのライセンス表示はapple-amlr。コードは公式READMEに記載のApple Sample Code Licenseに従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式GitHubリポジトリapple-aiml-research/ml-fastframesのルートでuv syncを実行。公式ガイドに従い、uv run hf download apple/FastFrames-L --include 'fastframes-l/*' --local-dir checkpoints と、uv run hf download Wan-AI/Wan2.1-T2V-14B --local-dir checkpoints/Wan2.1-T2V-14B を実行する。生成例は uv run python scripts/generate.py --model ff-l --checkpoint-dir checkpoints --prompt "A corgi surfing a wave at sunset" --seed 0 --output outputs/corgi.mp4 。公式READMEによる出力は832×480、81フレーム、16fps。

## 変更履歴

- 2026-12-23: 初回登録
