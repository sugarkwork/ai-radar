---
name: "Robust MADER"
genre: "other"
url: "https://github.com/mit-acl/rmader"
repo: "mit-acl/rmader"
license: "BSD-3-Clause"
language: "C++"
created: "2022-10-05"
updated: "2024-05-31"
archived: false
flags: ["unverified"]
risk_notes: "READMEはUbuntu 20.04／ROS Noeticでテストしたと記載。非Docker手順にはROS、Gurobi Optimizer、CGAL v4.12.4、GLPKなどが必要で、Docker手順にもGurobiライセンスファイルが必要。Gurobiの利用条件や費用は添付資料から確認できない。動作実績はREADMEの作者側の記載で、今回独立検証していない。"
stars: 132
forks: 17
open_issues: 12
size_kb: 149977
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138817493313671219"]
fetched_at: "2027-01-01T22:27:35.752791+00:00"
---

# Robust MADER

## 出来ること

- 通信遅延のある動的環境で、複数エージェントの軌道を計画するソフトウェア。READMEは分散型・非同期の計画器として説明し、10エージェントのシミュレーション実行例を掲載している。

## 目的・背景

- マルチエージェント軌道計画を通信遅延に対して頑健にすることを目的としている。READMEにはRA-L採択、ICRA 2023採択、およびICRA CAMRS WorkshopのBest Poster Award受賞との記載がある。

## 依存関係

- README記載では、ROSパッケージ、Gurobi Optimizer、CGAL v4.12.4、GLPKなどを使用する。インストールスクリプトが追加のROSパッケージを導入するとされている。Docker利用時はGurobiライセンスファイルが必要。

## 実行条件

- READMEはUbuntu 20.04／ROS Noeticでテストしたとしている。非Docker手順はROSが既にインストール済みであることを前提とする。Docker手順ではDockerのインストールに加え、Gurobi Web License Managerから取得したライセンスファイルを指定の場所に置くよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの非Docker手順は、作業用ワークスペースを作成し、`https://github.com/mit-acl/rmader.git` をcloneして `bash src/rmader/install_and_compile.sh` を実行する流れ。10エージェントのシミュレーションは `roscd rmader && cd script && python run_rmader.py` で実行し、パラメーターは `rmader.yaml` で変更できると記載されている。

## 変更履歴

- 2027-01-01: 初回登録
