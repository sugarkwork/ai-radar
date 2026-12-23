---
name: "SNUG: Self-Supervised Neural Dynamic Garments"
genre: "3d-motion"
url: "https://github.com/isantesteban/snug"
repo: "isantesteban/snug"
license: "unknown"
stars: 205
language: "Python"
created: "2021-11-20"
updated: "2022-06-08"
forks: 14
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 91706
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はSNUGの学習手順をこのリポジトリが提供するように読めるが、READMEはこのリポジトリについて学習済みモデルを実行するコードと説明している。学習手法の概要はREADMEにある一方、学習コードの提供はREADMEで確認できない。 READMEではライセンスが示されていません。SMPLとAMASSのデータ取得には各サイトへのサインインが必要とされています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135646599405879530"]
fetched_at: "2026-12-23T19:58:39.424699+00:00"
---

# SNUG: Self-Supervised Neural Dynamic Garments

## 出来ること

- READMEによると、このリポジトリには学習済みSNUGモデルを実行し、指定した動作シーケンスに対する変形済み衣服メッシュを生成するコードがあります。

## 目的・背景

- READMEの論文要約では、パラメトリック人体が着用する衣服の動的な3D変形を、事前計算した正解サンプルなしで学習する手法を説明しています。物理ベースの損失項を用いるという説明は手法の概要です。リポジトリの説明は学習済みモデルの実行コードを提供するものです。

## 依存関係

- README記載の要件は Python 3.8、TensorFlow 2.7、NumPy 1.21.4、SciPy 1.7.2 です。

## 実行条件

- READMEは仮想環境の作成と `pip install -r requirements.txt` を案内しています。実行にはSMPL 1.0.0（Python 2.7向け、shape PCs 10）のモデルファイルを `assets/SMPL` に置く手順と、AMASSのCMU動作データ（SMPL+Hモデル）を `assets/CMU` に展開する手順が記載されています。両データの取得には各サイトへのサインインが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 必要なSMPLモデルとCMU動作データを配置した後、READMEの例に従って `python run_snug.py --motion assets/CMU/07/07_02_poses.npz --garment tshirt --savedir tmp/07_02` を実行します。READMEのコマンド例であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-23: 初回登録
