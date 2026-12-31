---
name: "LexA"
genre: "eval"
url: "https://github.com/woominsong/LexA"
repo: "woominsong/LexA"
license: "unknown"
stars: 0
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 473
archived: false
flags: ["unverified"]
risk_notes: "投稿の「VRAM 61.2→63.8 GiB」「約25,600 tok/s」「LoRA比の正答率72.28%→88.76%」「推論速度低下4.7%」は、添付READMEで同じ条件の結果として確認できない。README掲載の合成伝記ベンチマークでは、GPU常駐アダプターを10.10Mに固定し、バンクを4Kから128Kへ拡大したとき、held-out QA正答率が26.65%から88.76%に上昇したとの記述がある。これはREADME記載の報告であり、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2138187081986027776"]
fetched_at: "2026-12-31T01:18:22.418790+00:00"
---

# LexA

## 出来ること

- CPU上にトークン列ごとの学習ベクトルを保持し、GPU上の小型アダプターが必要なベクトルを取得して隠れ状態と組み合わせる。READMEでは、合成伝記ベンチマークでGPU常駐アダプターのパラメーター数を10.10Mに固定し、バンクを4Kから128Kへ拡大した際、held-out QA正答率が26.65%から88.76%になったと報告している。

## 目的・背景

- GPUメモリを超える学習容量をCPUメモリ上の語彙バンクで扱うことを目指す。READMEは、1・2・3トークン列を検索し、文脈依存のゲートで取得ベクトルの寄与を調整すると説明している。

## 依存関係

- README記載の基本要件はPython 3.10以上、PyTorch 2.10以上。CUDA実行例はBF16とTritonを使い、互換性のあるCUDA版PyTorchと `.[cuda]` の導入を求める。

## 実行条件

- CPU用のオフライン例は小さなランダム初期化Qwen3を学習し、事前学習済み重みやデータセットを必要としない。独自テキストの微調整例はUTF-8の文書を1行ごとに用意する。READMEの既定では文書長は2〜256トークン。CUDA実行条件は互換性のあるCUDA版PyTorch。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのREADMEに従い、`python -m pip install -e ".[examples]"` を実行してから `python examples/quickstart.py` を実行する。独自テキストでの例は `examples/train.txt` をUTF-8の1行1文書に置き換え、README記載の `python examples/finetune.py ...` コマンドで実行する。

## 変更履歴

- 2026-12-31: 初回登録
