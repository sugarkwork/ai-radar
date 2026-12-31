---
name: "NVIDIA FLARE"
genre: "other"
url: "https://github.com/NVIDIA/NVFlare"
repo: "NVIDIA/NVFlare"
license: "Apache-2.0"
stars: 1077
language: "Python"
created: "2021-07-23"
updated: "2026-12-31"
forks: 342
open_issues: 117
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 187318
archived: false
flags: ["unverified"]
risk_notes: "投稿にある差分プライバシー、同態暗号、認証・権限管理、分散推論、および各フレームワークとの互換性は、提供されたREADMEの範囲では確認できない。README記載の精度はサンプル実行例で、結果は変動するとされている。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/EeAkkzdtv/status/2138207238653419868"]
fetched_at: "2026-12-31T05:21:27.100347+00:00"
---

# NVIDIA FLARE

## 出来ること

- 公式READMEは、組織や地域をまたいで協調するフェデレーテッドコンピューティング用の拡張可能なPython SDKと説明している。各拠点は元データを保持し、外部へ出す結果を管理できる。例として、サーバーがモデルを参加クライアントへ送り、各クライアントがローカルデータで学習し、更新を返し、サーバーが集約する流れを記載。2つのシミュレーションクライアントを使うPyTorch例がある。

## 目的・背景

- 組織間で元データを一か所に集めずに、承認されたローカル計算とアプリケーション定義の結果交換を調整する用途。READMEにはLLMのファインチューニング、統計・分析、独自ワークフローや展開方法への案内もある。

## 依存関係

- ローカル例はPython仮想環境で実行し、PyPIからNVFLAREを導入した後、例のrequirements.txtをインストールする手順。READMEの例では `python -m pip install "nvflare~=2.10.0rc"` が2.10リリース候補および2.10.x最終版を受け入れると記載。既に2.10以降なら最初の導入行を省略できる。

## 実行条件

- READMEのHello PyTorch例はCPU上で2つのシミュレーションクライアントを実行し、GPUもデータセットのダウンロードも不要と説明されている。仮想環境を用意し、例を取得して依存関係を入れた後 `python job.py --log_config progress` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 新しいPython仮想環境で `python -m pip install "nvflare~=2.10.0rc"`、`nvflare examples get hello-pt`、`cd hello-pt`、`python -m pip install -r requirements.txt`、`python job.py --log_config progress` の順に実行する。3ラウンド後、実行サマリーの `Completed` を確認する。READMEのサンプル実行では初期精度1%、最終グローバルモデルはsite-1で75%、site-2で77%だったとされるが、結果は変動すると明記されている。

## 変更履歴

- 2026-12-31: 初回登録
