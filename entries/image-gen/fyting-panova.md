---
name: "Panova 1.0"
genre: "image-gen"
url: "https://github.com/fyting/Panova"
repo: "fyting/Panova"
license: "MIT"
stars: 21
language: "Python"
created: "2026-12-16"
updated: "2026-12-20"
forks: 1
open_issues: 1
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 26144
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2133730716378611873"]
fetched_at: "2026-12-24T21:28:24.928674+00:00"
---

# Panova 1.0

## 出来ること

- 公式READMEは、FLUX.2-klein-base-9Bを基盤とする360°パノラマ生成、8-step生成、パノラマのinpainting・outpainting、高解像度detail enhancementを記載している。推論用コードとPanobenchのプロンプトセットを公開。学習コードとPanobenchの評価パイプラインは未収録と説明されている。

## 目的・背景

- READMEによると、データパイプラインでは1,220万候補から100万件のキャプション付きERPパノラマを選定した。モデル構成としてERP-aware geometric adaptation、Sphere-aware Detail LoRA、step- and region-aware on-policy distillation（SR-OPD）を挙げ、Panobenchで評価するとしている。

## 依存関係

- READMEの導入手順はPython 3.10環境、PyTorch 2.6.0（CUDA 11.8向けの例）、GitHub版diffusers、requirements.txtを示す。diffusersのFlux2KleinPipelineがimportできることを続行条件としている。ベースモデルFLUX.2-klein-base-9BとPanova重みが必要。ベースモデルはライセンス承諾後に取得する手順が記載されている。

## 実行条件

- README記載のプリセットは1k=1024×512、2k=2048×1024、4k=4096×2048。4kのtext-to-panoramaは約47GB VRAMをピーク使用すると記載。ネイティブ8k重みは未公開。Detailerの8192 strip decodeはピークallocated 118.25GB、reserved 127.80GBとREADMEに記載されている。これらはリポジトリ作者の記載値で、独立測定値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Python 3.10環境を作成し、利用するCUDAに合うPyTorchを導入、GitHub版diffusersとrequirements.txtをインストールしてFlux2KleinPipelineのimportを確認する。その後、ベースモデルとPanova重みを取得し、例として `CUDA_VISIBLE_DEVICES=0 bash scripts/infer_panova.sh --jobs examples/prompts_t2i.jsonl --out outputs/panova --resolution 2k` を実行する。各JSONL行が1ジョブ。inpainting・outpaintingは `task`、`face`、入力ERP画像、promptを指定して `scripts/infer_in_out_painting.sh` を実行する。

## 変更履歴

- 2026-12-24: 初回登録
