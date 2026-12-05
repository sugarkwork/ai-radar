---
name: "CoLa3D: Composable Latent 3D Decomposition"
genre: "3d-motion"
url: "https://github.com/Master-cai/CoLa3D"
repo: "Master-cai/CoLa3D"
license: "MIT"
created: "2026-11-03"
updated: "2026-11-04"
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 399236
archived: false
stars: 79
forks: 11
open_issues: 0
language: "Python"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Machinedelusion/status/2119959977288970288"]
fetched_at: "2026-11-26T10:21:52.284873+00:00"
---

# CoLa3D: Composable Latent 3D Decomposition

> 出典の確認日時: 2026-11-26 10:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、単一画像から3Dシーンを生成し、シーンを共有座標系上の個別オブジェクトメッシュに分解します。Free、Point、Maskの各プロンプトでデモを実行でき、生成メッシュは `outputs/demo/<mode>/image/geometry/post_standard/` に保存されます。

## 目的・背景

- CoLa3Dは「Composable Latent 3D Decomposition」の研究実装です。READMEにはNeurIPS 2026採択と記載され、論文へのリンクと引用情報が掲載されています。

## 依存関係

- READMEのインストール案内ではConda、NVIDIA GPU、CUDA 12.8、互換性のあるC++コンパイラを前提とし、`./setup.sh --new-env --all --eval --moge` で環境を構築します。第三者コード、事前学習モデル、データセットにはそれぞれのライセンスとアクセス条件が適用されます。

## 実行条件

- README記載のセットアップ対象はLinux、NVIDIA GPU、CUDA 12.8、互換性のあるC++コンパイラ、Condaです。3D-FRONTのPoint推論ではBlender 4.5実行ファイルのパスを `BLENDER_PATH` に設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `./setup.sh --new-env --all --eval --moge` を実行し、続けて `conda activate "$PWD/.env"` で環境を有効化します。デモは `python scripts/inference/demo.py --mode free`、`mask`、または `point` で起動できます。

## 変更履歴

- 2026-12-05: 初回登録
