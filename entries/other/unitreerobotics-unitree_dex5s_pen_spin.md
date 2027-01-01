---
name: "Unitree Dex5s Pen Spin"
genre: "other"
url: "https://github.com/unitreerobotics/unitree_dex5s_pen_spin"
repo: "unitreerobotics/unitree_dex5s_pen_spin"
license: "BSD-3-Clause"
stars: 116
language: "Python"
created: "2026-12-18"
updated: "2026-12-29"
forks: 14
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 21137
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は、学習不要の365バイトPython戦略、89.2%成功率、Python 3.12とNumPy/MuJoCoのみでCPU評価可能と説明する。一方READMEはSuperMimicによる人間動作模倣ベースの強化学習を説明し、シミュレーション実行要件としてLinux、uv、CUDA 13.0対応NVIDIA GPUを挙げ、評価コマンドに `evaluate.py` とチェックポイント指定を示している。 投稿にある365バイトのヒューリスティック戦略、89.2%の成功率、太いペンでの成功率、およびCPUのみでの評価手順は、添付READMEでは確認できない。READMEの手順にはLinux、Python 3.12、uv、CUDA 13.0対応NVIDIA GPUが必要と記載されており、投稿のPython 3.12＋NumPy/MuJoCoのみ・CPU実行という説明と異なる。READMEのベンチマークは事前学習済み方策について、シミュレーションで公称93.4%、外乱あり86.3%と記載。実機での動作はREADMEに画像と展開手順への案内があるが、ここでは独立確認していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/NFT_Chen/status/2137966480478384159"]
fetched_at: "2027-01-01T00:13:44.830623+00:00"
---

# Unitree Dex5s Pen Spin

## 出来ること

- Unitree Dex5sの22関節ハンドでペン回しを行う方策について、シミュレーションでの学習・再生・評価と実機展開用コードを提供する。READMEはSuperMimicを用いた人間動作模倣ベースの強化学習を説明し、事前学習済み方策のシミュレーション成功率を公称93.4%（公称条件）、86.3%（外乱あり）としている。

## 目的・背景

- READMEによると、Isaac LabとNewtonのロールアウトを使うGPU加速シミュレーション上で、微分可能な世界モデルに動作と手・ペン接触を学習させ、方策を最適化する。投稿が主張する学習不要の短いPython戦略とは手法が異なる。

## 依存関係

- READMEの導入手順はIsaac Lab 3.0、Newton、Python 3.12、uv、PyTorch 2.11.0（CUDA 13.0）、Warp 1.17.0、MuJoCoおよびMuJoCo Warp 3.15.0を記載。Isaac Labの指定コミットを隣接ディレクトリに取得して環境を構築する手順がある。

## 実行条件

- READMEのシミュレーション環境要件はLinux、Git、Python 3.12、uv、CUDA 13.0対応のNVIDIA GPU。フル学習は単一GPUで約48 GB VRAMを使用すると記載され、小さなGPUでは環境数を下げるよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入手順に従い、Isaac Labを指定コミットで取得し、uvでPython 3.12環境を作成、リポジトリのrequirements.txtを導入する。事前学習済み方策の再生は `CUDA_VISIBLE_DEVICES=0 PYTHONPATH=src python play.py --checkpoint checkpoints/ref_model.pt --reference`。評価は `CUDA_VISIBLE_DEVICES=0 PYTHONPATH=src python evaluate.py --checkpoint checkpoints/ref_model.pt --disturbance 0` または `--disturbance 1`。各コマンドは全10クリップを対象にクリップごと128試行、seed 42で評価するとREADMEにある。

## 変更履歴

- 2027-01-01: 初回登録
