---
name: "Flash-SoftDTW"
genre: "other"
url: "https://github.com/lifeiteng/Flash-SoftDTW"
repo: "lifeiteng/Flash-SoftDTW"
license: "Apache-2.0"
stars: 22
language: "Python"
created: "2026-11-20"
updated: "2026-11-22"
forks: 3
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 555
archived: false
flags: ["unverified"]
risk_notes: "速度倍率・長系列対応・精度検証などはREADMEに記載された作者側の報告です。記載のベンチマーク値はRTX PRO 6000 Blackwell Max-Q、PyTorch 2.13、CUDA 12.9、fp32等の条件に限定され、独立検証ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FeitengLi/status/2124421108204187863"]
fetched_at: "2026-12-26T22:40:10.256813+00:00"
---

# Flash-SoftDTW

## 出来ること

- PyTorchでsoft-DTWの値と期待アラインメントに相当する勾配を計算するライブラリです。READMEではCUDA/CPU、密・帯状計算、可変長バッチ、warp penalty、fp16/bf16入力などを挙げています。系列特徴から損失を作る`SoftDTWLoss`、コスト行列向けの`soft_dtw`、帯状コストの補助関数を提供します。

## 目的・背景

- 系列長が異なるデータの時間方向の対応付けを微分可能な損失として扱う用途を想定しています。READMEの例では系列特徴の比較とsoft-DTW divergenceを示しています。

## 依存関係

- README記載の要件はPyTorch、ninja、setuptools 77以上、PyTorchビルドに対応したC++コンパイラです。GPUカーネルをビルドする場合はPyTorchと一致するCUDA Toolkitも必要です。

## 実行条件

- READMEではPyTorch 2.13 + CUDA 12.9およびPyTorch 2.15 CPUでのテストを記載しています。CUDA有効のPyTorchとCUDA Toolkitが見つかる場合にCUDAカーネルをビルドし、Toolkitがない場合はCPUバックエンドをビルドすると説明しています。入力dtypeや帯状モードなどの詳細な制約は公式READMEを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyTorchを先に導入し、`pip install flash-softdtw-torch --no-build-isolation`でインストールします。READMEの最小例では`import flash_softdtw as fsd`、`fsd.SoftDTWLoss(gamma=0.1, metric="sqeuclidean")`で損失を作り、`loss.backward()`で勾配を計算しています。

## 変更履歴

- 2026-12-26: 初回登録
