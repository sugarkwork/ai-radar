---
name: "FlashTopK"
genre: "model-serving"
url: "https://github.com/Tencent-Hunyuan/FlashTopK"
flags: ["unverified"]
risk_notes: "READMEの性能値（学習済みindexerで1.7～3.3倍、未学習で1.2～2.0倍）は作者の報告であり、ここでは独立検証していない。投稿の「1Mで5.32秒から1.62秒」という値は、添付READMEでは確認できない。対応GPUはNVIDIA Hopper（SM90）、SM100、SM103。"
repo: "Tencent-Hunyuan/FlashTopK"
stars: 69
forks: 14
open_issues: 4
size_kb: 1739
language: "Python"
created: "2026-11-05"
updated: "2026-12-11"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 12
commit_cadence: "weekly"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/NFT_Chen/status/2121346806668050677"]
fetched_at: "2026-12-12T13:27:56.182185+00:00"
---

# FlashTopK

## 出来ること

- 学習・推論向けのlearned sparse attentionで、クエリごとに指定ウィンドウ内の正確なTop-Kキーを選択するGPUカーネル。READMEは決定性をうたい、同点時はk番目のスコアで最小のキーインデックスを保持すると説明している。公式README: https://github.com/Tencent-Hunyuan/FlashTopK

## 目的・背景

- READMEによると、FlashTopKはスコア計算とTop-K選択を融合し、学習済み・未学習のindexerの双方で高速化を狙う。全長の密なスコア計算とFlashInfer Top-Kとの比較で、全prefill時に学習済みindexerは1.7～3.3倍、未学習indexerは1.2～2.0倍高速と作者が報告している。比較条件や再現手順はREADMEからperformance reportおよびreproduce/README.mdに案内されている。これらは作者の報告値。

## 依存関係

- README記載: Python 3.10以上、PyTorch 2.6以上、Triton 3.3以上、CuTe DSL（nvidia-cutlass-dsl）4.5以上。インストール例は `pip install flashtopk`。

## 実行条件

- READMEの対応表では、NVIDIA Hopper（SM90: H800、H20、H100、H200）、SM100、SM103に対応し、FP8またはBF16を扱う。topkは4096まで。SM100 GPUではCUDA 12.8以上のドライバーが必要。READMEはGLM-5.1、GLM-5.2、GLM-5.3、GLM-5.3-Flash、Hy4-previewのindexer（32 heads × 128）を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、依存環境を用意して `pip install -e .` でソースからインストールする。Pythonで `import flashtopk` し、GPU上のq、kv、weights、各クエリのウィンドウ開始位置ks・終了位置keを用意して、`flashtopk.select(q, kv, weights, ks, ke, kv_scales, topk=2048)` を呼ぶ。FP8キーではキーごとのkv_scalesが必要。初回呼び出しでは必要なカーネルをコンパイルし、READMEによると合計約15秒かかる。事前コンパイルには `flashtopk.Selector(topk=2048, dtype=...).plan(max_rows, max_kv)` を使う。

## 変更履歴

- 2026-12-12: 初回登録
