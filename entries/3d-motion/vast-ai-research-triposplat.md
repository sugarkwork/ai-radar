---
name: "TripoSplat"
genre: "3d-motion"
url: "https://github.com/VAST-AI-Research/TripoSplat"
repo: "VAST-AI-Research/TripoSplat"
license: "MIT"
stars: 1560
language: "Python"
created: "2026-06-01"
updated: "2026-08-13"
forks: 171
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4717
archived: false
flags: ["unverified"]
risk_notes: "README記載の品質・対応範囲・用途上の効果は作者側の説明で、独立した実機検証は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/mnscz133680/status/2138983731478270444"]
fetched_at: "2027-01-01T18:35:16.197251+00:00"
---

# TripoSplat

## 出来ること

- 公式READMEは、1枚の2D画像から高品質で可変数の3D Gaussianを生成すると説明している。Gaussian数は最大262,144で、見た目の品質とレンダリングコストの調整に使えるとしている。作者は幅広い画像スタイルへの対応をうたっているが、生成品質や個別用途での結果は独立確認していない。

## 目的・背景

- TripoAI開発のTripoSplat推論用リポジトリ。READMEはアセット作成、AR/VR、ゲーム開発、シミュレーション環境などを用途例に挙げる。学習コードは別リポジトリと明記されている。

## 依存関係

- READMEの例ではPyTorchとtorchvisionを環境に合わせて導入し、numpy、safetensors、pillow、tqdmをインストールする。モデル重みはHuggingFaceまたはModelScopeから取得する手順が記載されている。

## 実行条件

- READMEは「Runs on any platform」と記載する一方、PyTorchとtorchvisionは利用環境に合わせて導入するよう案内している。OS、必要なGPU・メモリ、対応するPyTorch等の版はREADMEに記載がなく不明。出力の`.ply` / `.splat`は3D Gaussian viewerで可視化できるとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、HuggingFace CLIで`hf download VAST-AI/TripoSplat --local-dir ckpts/`を実行して重みを取得し、環境に合うPyTorchとtorchvision、および`numpy safetensors pillow tqdm`を導入して`python run_example.py`を実行する。出力`.ply` / `.splat`の可視化例としてSparkJSとSuperSplatが挙げられている。

## 変更履歴

- 2027-01-01: 初回登録
