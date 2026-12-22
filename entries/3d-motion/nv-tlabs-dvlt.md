---
name: "Déjà View (DVLT)"
genre: "3d-motion"
url: "https://github.com/nv-tlabs/dvlt"
flags: ["unverified"]
risk_notes: "投稿の117Mパラメータという数値は取得済みREADMEでは確認できない。性能比較は作者の報告であり、独立実測は未確認。ライセンスは取得情報から確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "nv-tlabs/dvlt"
stars: 602
forks: 36
open_issues: 7
size_kb: 13550
language: "Python"
created: "2026-05-30"
updated: "2026-11-13"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2122534441205788678"]
fetched_at: "2026-12-22T13:11:33.776524+00:00"
---

# Déjà View (DVLT)

## 出来ること

- 順不同の画像群から画素ごとの光線、深度、信頼度、カメラ姿勢を推定する。推論結果から3D点群を取得でき、ブラウザーUIやオフライン出力も用意されている。

## 目的・背景

- 共有するTransformerブロックを反復し、推論時に反復回数Kで計算量を調整する。作者は大型のフィードフォワードモデルに匹敵または上回る性能を報告している。READMEには複数データセットの評価値が掲載されている。

## 依存関係

- PyTorch、torchvision、Accelerate、Hydraを使用する。ベースライン評価には各上流パッケージの別途インストールが必要。W&Bのログ記録は任意。

## 実行条件

- READMEの環境構築例はPython 3.12、PyTorch 2.5.1、CUDA 12.4。推論例ではbf16、画像サイズ504、パッチサイズ14を使用する。最低GPUメモリ要件は取得済みREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、そのルートで以下を実行する。
```bash
conda create -n dvlt python=3.12 && conda activate dvlt
conda install pytorch=2.5.1 torchvision pytorch-cuda=12.4 -c pytorch -c nvidia -c conda-forge
pip install -e .[all]
python -m dvlt.scripts.gradio_demo --offline --input /path/to/scene_dir --models dvlt
```
READMEによると、出力はdemo_outputs/<sequence_name>/内の.glbと.rrd。ブラウザーUIは `python -m dvlt.scripts.gradio_demo` で起動する。

## 変更履歴

- 2026-12-22: 初回登録
