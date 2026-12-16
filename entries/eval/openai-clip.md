---
name: "CLIP"
genre: "eval"
url: "https://github.com/openai/CLIP"
repo: "openai/CLIP"
stars: 34733
forks: 4069
open_issues: 276
size_kb: 9143
language: "Jupyter Notebook"
created: "2020-12-16"
updated: "2026-03-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:07:00.965336+00:00"
---

# CLIP

## 出来ること

- 公式READMEによると、CLIPは画像とテキストのペアで学習したニューラルネットワークで、画像に対して自然言語の候補文との関連度を予測する。READMEにはCIFAR-100のクラス名を候補にしたゼロショット予測例もある。READMEはImageNetのゼロショット評価で元のResNet50に匹敵したと報告しているが、これはREADME記載の評価結果であり、独立実測ではない。

## 目的・背景

- READMEでは、元のImageNetラベル付き1.28M例を使わずにゼロショット性能を得ることを含む、コンピュータビジョン上の課題への取り組みとして説明している。

## 依存関係

- README記載の導入ではPyTorch 1.7.1以降、torchvision、ftfy、regex、tqdmを使用する。

## 実行条件

- READMEの例ではCUDA GPUまたはCPUで実行できる。GPU環境では適切なCUDA Toolkit版を選び、GPUのない環境ではcpuonlyを使うよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCUDA環境向け手順は、PyTorch 1.7.1とtorchvisionをcondaで導入し、`pip install ftfy regex tqdm` と `pip install git+https://github.com/openai/CLIP.git` を実行する。続いてPythonから `clip.load("ViT-B/32", device=...)` でモデルを読み込み、画像を前処理し、`clip.tokenize(...)` で候補文をトークン化してモデルに渡す。モデルのダウンロードが必要な場合は `clip.load` が行うとREADMEに記載されている。

## 変更履歴

- 2026-12-16: 初回登録
