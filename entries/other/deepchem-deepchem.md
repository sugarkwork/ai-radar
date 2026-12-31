---
name: "DeepChem"
genre: "other"
url: "https://github.com/deepchem/deepchem"
repo: "deepchem/deepchem"
stars: 7237
forks: 2541
open_issues: 1374
size_kb: 599093
language: "Python"
created: "2015-09-24"
updated: "2026-08-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138365255017439453"]
fetched_at: "2026-12-31T18:47:52.890081+00:00"
---

# DeepChem

## 出来ること

- READMEでは、創薬、材料科学、量子化学、生物学での深層学習利用を支援するオープンソースのツールチェーンとして説明されている。チュートリアルと例が用意され、分子機械学習や計算生物学の学習・応用を始める手がかりになる。科学的な予測精度や実験上の有効性は、このREADMEだけでは確認していない。

## 目的・背景

- READMEに記載された目的は、創薬、材料科学、量子化学、生物学における深層学習ツールへのアクセスを広げること。プロジェクトはオープンソースのコントリビューターによって管理されている。

## 依存関係

- 必須パッケージとしてjoblib、NumPy、pandas、scikit-learn、SciPy、RDKitが挙げられている。TensorFlow、PyTorch、JAXを使うモデルには個別の追加インストールが必要。ほかにも任意の依存パッケージがあり、クラスによって必要条件が異なる場合がある。

## 実行条件

- README記載の対応Python版は3.7〜3.10。GPUを使う場合はCUDAを用意し、選択した深層学習フレームワークのGPU向け導入手順に従うよう案内されている。READMEに記載された条件の現行版での適用可否は別途確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された安定版の基本導入は `pip install deepchem`。conda-forgeを使う場合は `conda install -c conda-forge deepchem`。TensorFlow、PyTorch、JAX向けの追加依存は、それぞれ `pip install deepchem[tensorflow]`、`pip install deepchem[torch]`、`pip install deepchem[jax]`。導入後は公式チュートリアルから学習を始められる。

## 変更履歴

- 2026-12-31: 初回登録
