---
name: "Hugging Face Diffusers"
genre: "image-gen"
url: "https://github.com/huggingface/diffusers"
repo: "huggingface/diffusers"
license: "Apache-2.0"
stars: 35204
language: "Python"
created: "2022-05-30"
updated: "2026-12-24"
forks: 7627
open_issues: 1829
commits_30d: 63
commit_cadence: "daily"
commits_90d: 100
size_kb: 122052
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137222474534171017"]
fetched_at: "2026-12-27T23:29:38.895017+00:00"
---

# Hugging Face Diffusers

## 出来ること

- 拡散モデルの推論パイプライン、ノイズスケジューラ、事前学習済みモデルを提供し、画像・音声・分子の3D構造の生成に利用できる。テキストから画像を生成する例では、`DiffusionPipeline.from_pretrained`でモデルを読み込み、プロンプトを渡して画像を得る。

## 目的・背景

- READMEでは、推論を簡単に始める用途と、拡散モデルの学習・独自システム構築の双方に使えるモジュール式ツールボックスとして説明されている。

## 依存関係

- READMEのPyTorch向けインストール例は`pip install --upgrade diffusers[torch]`。Condaの例は`conda install -c conda-forge diffusers`。PyTorchの導入はPyTorch公式ドキュメントを参照するよう案内されている。

## 実行条件

- Quickstart例はPyTorchを使い、実行デバイスとして`cuda`のほか`mps`、`xpu`、`cpu`を記載。モデル取得に`from_pretrained`を使う。READMEは環境に応じた具体的なハードウェア要件を示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyTorch環境に`diffusers[torch]`をインストールし、`DiffusionPipeline.from_pretrained("stable-diffusion-v1-5/stable-diffusion-v1-5", dtype=torch.float16)`でモデルを読み込む。`pipeline.to("cuda")`（または`mps`、`xpu`、`cpu`）の後、`pipeline("...プロンプト...").images[0]`で画像を生成する。

## 変更履歴

- 2026-12-27: 初回登録
