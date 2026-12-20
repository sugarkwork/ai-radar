---
name: "LaMa: Resolution-robust Large Mask Inpainting with Fourier Convolutions"
genre: "image-gen"
url: "https://github.com/advimman/lama"
repo: "advimman/lama"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEではYandexの配布リンクが利用できなくなったと記載され、Google Driveからのモデル取得先を案内しています。案内先の現在の利用可否や配布物の内容は未確認です。README掲載の手順は実機で検証していません。"
stars: 10462
forks: 1086
open_issues: 133
size_kb: 8938
language: "Jupyter Notebook"
created: "2021-08-30"
updated: "2025-02-05"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:28:52.190701+00:00"
---

# LaMa: Resolution-robust Large Mask Inpainting with Fourier Convolutions

## 出来ること

- 画像とマスクを使った画像補完（inpainting）の推論を実行できます。READMEは、事前学習済みモデルを取得し、画像・マスクを用意して `bin/predict.py` を実行する手順を案内しています。高解像度への一般化などの性能説明はREADME著者らの主張です。

## 目的・背景

- LaMaはFourier Convolutionsを用いる大規模マスク画像補完手法として紹介されています。READMEでは、訓練時の256×256より大きい約2K解像度への一般化や周期構造の補完性能を述べています。これらは著者らの記述であり、この候補では独立に検証していません。

## 依存関係

- READMEのvirtualenv手順はPython 3、PyTorch 1.8.0、torchvision 0.9.0を指定し、リポジトリの `requirements.txt` をインストールします。Conda手順は `conda_env.yml` による環境作成に加え、PyTorch関連パッケージと pytorch-lightning 1.2.9 のインストールを案内しています。Docker経由の推論手順もあります。

## 実行条件

- READMEにはLinux向けのvirtualenv・Conda手順と、DockerでCPUまたはCUDAを使う推論手順があります。ホスト実行では `TORCH_HOME` と `PYTHONPATH` をリポジトリのディレクトリに設定するよう記載されています。ほかのOSでの条件はREADMEのこの手順からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、README記載のvirtualenv、Conda、またはDockerの環境を用意します。\n2. README掲載のリンクから事前学習済みモデルを取得して展開します。\n3. 画像とマスクを同じフォルダに置き、`[images_name]_maskXXX[image_suffix]` の形式にします。必要に応じて `configs/prediction/default.yaml` の `image_suffix` を指定します。\n4. リポジトリ直下で `export TORCH_HOME=$(pwd) && export PYTHONPATH=$(pwd)` を設定し、`python3 bin/predict.py model.path=$(pwd)/big-lama indir=$(pwd)/LaMa_test_images outdir=$(pwd)/output` を実行します。Docker実行例とrefinement付きのコマンドもREADMEにあります。

## 変更履歴

- 2026-12-20: 初回登録
