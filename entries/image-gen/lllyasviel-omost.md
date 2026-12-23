---
name: "Omost"
genre: "image-gen"
url: "https://github.com/lllyasviel/Omost"
flags: ["unverified"]
risk_notes: "元投稿はStoryboardに分類しているが、READMEが説明するのは画像構成と生成であり、絵コンテ専用機能は確認できない。量子化モデルは一部の旧世代GPUで動作に問題が生じる可能性があると作者が記載している。"
repo: "lllyasviel/Omost"
stars: 7593
forks: 431
open_issues: 87
size_kb: 140
language: "Python"
created: "2024-05-29"
updated: "2024-07-26"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:47:00.546144+00:00"
---

# Omost

## 出来ること

- LLMがCanvas用のコードを生成し、画像生成器の実装で描画する。READMEには全体説明、物体の位置や距離を指定する局所説明、対話による編集の例がある。

## 目的・背景

- LLMのコード生成能力を画像の構成に利用するプロジェクト。作者はLlama 3とPhi 3の派生モデルに基づく事前学習済みLLMを3つ提供すると説明している。

## 依存関係

- READMEの導入手順ではPython 3.10、Conda、torch、torchvision、requirements.txt記載のパッケージを使用する。量子化LLMにはbitsandbytesが必要。

## 実行条件

- ローカル導入にはNVIDIA GPUのVRAM 8GBが必要とREADMEに記載されている。導入例はCUDA 12.1向けPyTorch配布元を使用する。公式Hugging Face Spaceも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Space https://huggingface.co/spaces/lllyasviel/Omost を利用するか、以下のREADME記載手順で起動する。
```bash
git clone https://github.com/lllyasviel/Omost.git
cd Omost
conda create -n omost python=3.10
conda activate omost
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
python gradio_app.py
```

## 変更履歴

- 2026-12-23: 初回登録
