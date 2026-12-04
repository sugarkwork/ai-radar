---
name: "DeepSeek-V4.1 Looped Reasoning R5-A@300 — Loop Eval Kit"
genre: "eval"
url: "https://github.com/jasontitus/dsv41-loop-eval"
repo: "jasontitus/dsv41-loop-eval"
license: "MIT"
stars: 55
language: "Python"
created: "2026-12-01"
updated: "2026-12-02"
forks: 5
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 99
archived: false
flags: ["unverified"]
risk_notes: "推論品質や性能に関する数値・効果は配布者の説明であり、READMEから独立した評価結果は確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/realfxw/status/2128157251408130055"]
fetched_at: "2026-12-03T00:20:55.012788+00:00"
---

# DeepSeek-V4.1 Looped Reasoning R5-A@300 — Loop Eval Kit

## 出来ること

- DeepSeek-V4.1-Flash-1017向けに、ループ推論アダプターを使った推論と評価を行うキット。READMEではApple Silicon向けsushiとNVIDIA CUDA向けvLLMの2経路、およびLiveCodeBench v6の問題セットを使う評価手順を案内している。ループ推論による品質・性能向上は配布者の説明で、独立に確認された結果ではない。

## 目的・背景

- 配布者は、DeepSeek-V4.1-Flash-1017で中間層を反復する構成（README記載ではL24–35を12回ループし、L36–39をcodaとする）を提供し、Apple SiliconとCUDA環境で利用・評価できるようにしている。

## 依存関係

- Apple Silicon経路はsushiとSTQ-1.75bpwまたはSTQ-2.7bpwの重みパックを使用する。CUDA経路はvLLM >= 0.34.1rc1 nightlyとdsv41_loopプラグインを使用する。新規取得時のモデルや重みのディスク容量はREADME記載の配布者見積もり。

## 実行条件

- Apple SiliconはmacOS 26.2以降、64 GB以上を推奨し、48 GBは配布者が試験的な選択肢として記載。CUDAは4基以上の94 GB以上GPU、または8基の80 GB H100等を案内している。必要メモリー・ストレージの記載はREADME上の条件で、実機での動作確認を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Apple SiliconではREADME記載のinstall_mac.shを実行し、CUDAではvLLM >= 0.34.1rc1 nightly環境でinstall_cuda.shを実行する。評価キットはGitHub Releasesのtar.gzを展開し、例として ./run_friend_eval 2 --suite smoke4 を実行する。READMEはコマンドを提示しているが、この確認では実行していない。

## 変更履歴

- 2026-12-04: 初回登録
