---
name: "H3-Tiny"
genre: "video-gen"
url: "https://github.com/fuyi25/MiniMax-H3-Tiny"
repo: "fuyi25/MiniMax-H3-Tiny"
license: "Apache-2.0"
stars: 204
language: "Python"
created: "2026-11-19"
updated: "2026-11-24"
forks: 10
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 122553
archived: false
flags: ["unverified"]
risk_notes: "VRAM使用量、速度、出力品質に関する値や説明はREADMEの作者報告であり、独立実測ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2123825447977017606"]
fetched_at: "2026-12-26T04:05:53.556263+00:00"
---

# H3-Tiny

## 出来ること

- MiniMax H3を構造化プルーニングした17B・14Bのチェックポイントと推論コードを提供する。READMEでは、テキストと参照画像からの動画・音声生成、first/last frameからの動画生成、テキストのみの動画生成、ComfyUI用チェックポイントを案内している。17Bのプルーニング版は50ステップ、few-step版は既定6ステップ（4以上）と記載。

## 目的・背景

- READMEによると、元の33.1Bモデルを小さくするため、AdaLN射影のrank-8近似、音声への影響を考慮した50ブロック中8ブロックの除去を行い、17B版を作成。14B版ではFFNを14336から9792チャネルに狭め、33Bモデルからの蒸留による短い回復学習を行うとしている。プルーニングコードと推論コードは公開済みで、回復学習・few-step蒸留コードはREADME上で未公開扱い。

## 依存関係

- README記載のインストール依存はtorch>=2.6、torchaudio、diffusers>=0.42、safetensors、transformers。FlashAttention-3を使う場合は追加で`kernels`パッケージと`pip install -e .[fa3]`が必要。

## 実行条件

- READMEでは公式MiniMax H3のdiffusers形式チェックポイントを必要としており、テキストエンコーダー、VAE、processorに使用する。自分でプルーニングする場合は33B transformerも必要。推論例はCUDAデバイスを使用し、`--offload`で約110 GB未満のGPUに収める方法を記載。FlashAttention-3はHopper GPUで利用し、その他はPyTorch SDPAを使うと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、依存関係を`pip install -e .`で導入し、`python scripts/infer.py --weights <checkpoint> --base-model <MiniMax-H3のパス> --prompt "<Picture 1> ..." --references ref1.png --num-frames 124 --out outputs/`を実行する。few-step版は既定6ステップで、`--steps 4`または`--steps 8`の例がある。ComfyUIでは単一ファイルチェックポイントを`ComfyUI/models/diffusion_models/`に置き、few-step版はリポジトリのノードをcustom_nodesへリンクして専用LoaderとSigmasノードを使う手順が記載されている。

## 変更履歴

- 2026-12-26: 初回登録
