---
name: "GPU Lab"
genre: "eval"
url: "https://github.com/Dyluhn/gpu-lab"
repo: "Dyluhn/gpu-lab"
license: "Apache-2.0"
stars: 56
language: "Python"
created: "2026-12-07"
updated: "2026-12-27"
forks: 2
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 3215
archived: false
flags: ["unverified"]
risk_notes: "READMEではNVIDIA CUDAとIntel Level Zeroは実験的対応で、実機テストは未実施とされている。掲載された性能値はAMD Radeon AI PRO R9700上のローカル実行結果としてREADMEが報告したもので、独立実測ではない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138191374440702424"]
fetched_at: "2026-12-30T12:47:50.907941+00:00"
---

# GPU Lab

## 出来ること

- GPUカーネルの比較、トレースからの高コスト処理の特定、編集後の数値参照との照合、推論エンジンの評価、性能回帰チェックを行う。推論エンジンはPython、HTTP、ローカル実行ファイル経由でテストできる。

## 目的・背景

- ベースラインを固定した比較で、カーネルや推論エンジンの変更による性能差と回帰を評価するためのツールキット。READMEにはAMD Radeon AI PRO R9700での選択した実行結果が掲載されている。

## 依存関係

- GPUを使わないサンプルトレースの分析はLinuxとPython 3.11以降、uvを使う手順が記載されている。HIPカーネル比較にはROCmとhipcc、PyTorch実装の比較にはROCm、CUDA、またはXPU対応のPyTorch環境が必要。

## 実行条件

- README記載の基本手順はLinux向け。リモート推論エンジンのテストと保存済みトレースの分析はローカルGPUなしでも可能。AMD RDNA 4では実機テスト結果があり、NVIDIA CUDAとIntel Level Zeroは実験的対応で、実機テストは未実施と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GPUなしで試す場合はREADMEのuvインストール例に従ってツールを導入し、`gpu-lab init sample --template demo`、`gpu-lab feedback rank sample/fixtures/kernel_trace.csv --top 3`、`gpu-lab run sample --out runs/demo`を実行する。HIPカーネル比較ではREADMEの例に従い、ベースラインと候補をビルドして`gpu-lab feedback run`で比較する。

## 変更履歴

- 2026-12-30: 初回登録
