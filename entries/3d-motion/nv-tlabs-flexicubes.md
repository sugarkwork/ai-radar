---
name: "FlexiCubes"
genre: "3d-motion"
url: "https://github.com/nv-tlabs/FlexiCubes"
repo: "nv-tlabs/FlexiCubes"
license: "Apache-2.0"
stars: 874
language: "Python"
created: "2023-09-14"
updated: "2025-04-04"
forks: 58
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 18199
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137186756134936749"]
fetched_at: "2026-12-27T16:04:04.187493+00:00"
---

# FlexiCubes

## 出来ること

- SDFからメッシュを抽出し、抽出メッシュに対する幾何・画像・物理目的の勾配ベース最適化に利用できる表現と実装。READMEには、ランダム初期化したSDFから参照メッシュへ形状を最適化する例と、既知SDFから最適化なしでメッシュを抽出する例が記載されている。

## 目的・背景

- 抽出メッシュの形状を最適化する際に、目的関数や正則化をメッシュに対して定義できるよう設計された高品質な等値面表現。READMEは、再構成目的と、パネル製作性を促すdevelopability正則化の例を説明している。これらはREADMEに記載された用途・説明であり、個別環境での再現性や実用効果は独立確認していない。

## 依存関係

- README記載の例では、Python 3.9、PyTorch 1.12.0、torchvision 0.13.0、torchaudio 0.12.0、CUDA Toolkit 11.3、imageio、trimesh、tqdm、matplotlib、torch_scatter、ninja、nvdiffrast、Kaolin 0.15.0を使用する。FlexiCubesのコア関数はKaolin v0.15.0以降にも含まれる。

## 実行条件

- READMEはConda環境の作成と依存関係の導入後、examplesディレクトリでデータを取得し、optimize.pyを実行する手順を掲載。全データを取得せずに試す場合の例としてexamples/data/inputmodels/block.objも記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：Conda環境と依存関係を導入し、examplesディレクトリへ移動して `python optimize.py --ref_mesh data/inputmodels/block.obj --out_dir out/block` を実行する。可視化と出力メッシュは `out/block` に生成されるとREADMEにある。

## 変更履歴

- 2026-12-27: 初回登録
