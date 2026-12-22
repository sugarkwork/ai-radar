---
name: "IDPFold2"
genre: "other"
url: "https://github.com/Junjie-Zhu/IDPFold2"
repo: "Junjie-Zhu/IDPFold2"
license: "MIT"
stars: 63
language: "Python"
created: "2024-09-24"
updated: "2026-12-18"
forks: 6
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 10
size_kb: 1143
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/peter_xie3/status/2135022883281801671"]
fetched_at: "2026-12-21T16:23:01.977444+00:00"
---

# IDPFold2

## 出来ること

- READMEによると、IDPFold2はMixture-of-Expertsとflow matchingを組み合わせた生成フレームワークで、タンパク質の構造アンサンブルをモデル化する。単量体と多量体の推論に対応し、学習・推論コードと評価用スクリプトを含む。性能や予測精度の独立検証はここでは行っていない。

## 目的・背景

- READMEでは、PDB、mdCATH、IDRome-o、AF-CALVADOSを組み合わせたデータで学習し、BioEmu-BenchmarksとPeptoneBenchで評価したと説明している。

## 依存関係

- READMEはconda環境をenvironment.yamlから作成し、fair-esmを追加でインストールしてからプロジェクトをインストールする手順を示す。PyTorch 2.0以上のバッジが掲載されている。MegaBlocksは任意の高速化実装として案内されているが、著者は自モデルでの高速化効果を未検証としている。

## 実行条件

- READMEにはPython 3.11のバッジがあり、CPUテストはPython 3.11でGitHub Actionsでも実行するとある。著者の実装では、Ascend 910B（64G）で全テストタンパク質にmax_batch_length=6000が機能したと記載されている。GPUや他の環境での実行条件はREADMEの記載だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推論手順は、リポジトリをcloneし、`conda env create -f environment.yaml`、`pip install fair-esm`、`pip install .`を実行して環境を用意する。Zenodoから推論用チェックポイント`IDPFold2_ema_0.999_260114.pth`を取得する。入力CSVには`test_case`と`sequence`の2列を用意し、`python src/inference.py prefix=MONOMER ckpt_dir=/PATH/TO/CHECKPOINT/IDPFold2_ema_0.999_260114.pth plm_emb_dir=./embeddings csv_dir=/PATH/TO/INPUT/SEQUENCES nsamples=100 max_batch_length=6000`を実行する。多量体では配列を`:`で連結し、`load_multimer=True`を加える。これはREADME記載の手順であり、実機での再現確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
