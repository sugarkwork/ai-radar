---
name: "LeetCUDA：CUDA学習ノート・カーネル実装集"
genre: "other"
url: "https://github.com/xlite-dev/LeetCUDA"
repo: "xlite-dev/LeetCUDA"
license: "GPL-3.0"
stars: 12345
language: "TeX"
created: "2022-12-17"
updated: "2026-12-06"
forks: 1292
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 98
size_kb: 667564
archived: false
flags: ["unverified"]
risk_notes: "HGEMMのcuBLAS比98〜100%などの性能値はREADMEに記載された作者側の報告で、独立した再測定や再現性は確認していない。READMEにはCUDA 13系の導入例とBlackwell向け実行例があるが、他のGPU・環境での動作条件は確認していない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Chenfacai0/status/2130404046066319871"]
fetched_at: "2026-12-29T00:49:32.459525+00:00"
---

# LeetCUDA：CUDA学習ノート・カーネル実装集

## 出来ること

- CUDA学習ノートとオンライン文書、200以上のCUDAカーネル課題、HGEMMやFlashAttentionの実装例を参照できる。READMEには100以上のLLM/CUDAブログ記事も案内されている。

## 目的・背景

- CUDAの基礎からカーネル最適化まで学ぶためのオープンソースの学習ノート集。READMEは、正しさを先に確かめてから速度を上げ、ライブラリ級の性能に近づける学習の流れを紹介している。

## 依存関係

- READMEのQuick Startでは、最新のcuBLASとcuDNN、ccacheのインストールを案内している。記載コマンドはCUDA 13系パッケージを指定している。

## 実行条件

- READMEにはBlackwell向けの例として、CUDA 13.2以上を推奨し、sm_120aを指定してビルド・ベンチマークを実行する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、サブモジュールを初期化してkernels/interviewへ移動する。READMEの例ではcuBLAS・cuDNN・ccacheを導入後、Blackwell向けに「./build.sh --arch sm_120a」を実行し、「./bin/leetcuda_bench_sm120a.bin --bench」でベンチマークする。

## 変更履歴

- 2026-12-29: 初回登録
