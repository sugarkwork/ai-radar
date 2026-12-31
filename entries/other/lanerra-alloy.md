---
name: "Alloy"
genre: "other"
url: "https://github.com/Lanerra/alloy"
repo: "Lanerra/alloy"
license: "Apache-2.0"
stars: 2
language: "Python"
created: "2026-12-26"
updated: "2026-12-28"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 430
archived: false
flags: ["unverified"]
risk_notes: "READMEの添付本文は「SFTv5 subsequently added 44M supervised tar」で途切れているため、それ以降の記述は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138252271599112390"]
fetched_at: "2026-12-31T12:29:48.729347+00:00"
---

# Alloy

## 出来ること

- 再帰型言語モデルをゼロから学習し、アーキテクチャを変更してHugging Face Transformers向けにエクスポートできる。READMEには67M・161M構成、独自テキストでの学習、チェックポイントからの再開、エクスポート後の生成例がある。

## 目的・背景

- READMEは、161M Previewで使われたAlloyモデル、CUDAフィールドカーネル、Hybrid Muon/AdamWオプティマイザー、32,768トークンのトークナイザーをリポジトリに含むと説明している。学習は重みを指定するか実行を再開しない限りランダム初期化から始まる。

## 依存関係

- READMEに記載されたもの: Python 3.11以上、PyTorch、依存パッケージ一覧（requirements.txt）。NVIDIA GPUを使う場合はLinux、CUDA版PyTorch、および対応するTritonパッケージが必要。CPU経路では標準PyTorch演算を使う。

## 実行条件

- CPUでの67Mサンプル実行には約1 GBのディスク容量が必要とREADMEに記載。CPU例は同梱テキストで3回のオプティマイザー更新を行う。GPU学習例はCUDAとBF16を指定しているが、必要なGPU機種・VRAM量は本文で特定されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.11以上の仮想環境を作り、利用環境に合うPyTorchを先に導入する。READMEの例: `python -m pip install -r requirements.txt`、`python train.py --config configs/67m.json`。同梱ストーリーでCPU実行する例は `python prepare.py examples/lighthouse.txt --out data/demo.bin` の後に `python train.py --config configs/67m.json --data data/demo.bin --out runs/demo --device cpu --seq-len 32 --steps 3`。

## 変更履歴

- 2026-12-31: 初回登録
