---
name: "NInfer-all"
genre: "model-serving"
url: "https://github.com/iamwavecut/ninfer-all"
flags: ["unverified"]
risk_notes: "unverified。速度とメモリ要件はREADMEの記述。実用性・再現性は未確認。添付範囲では具体的なビルドコマンドと依存ライブラリの版を確認できない。"
repo: "iamwavecut/ninfer-all"
stars: 638
forks: 114
open_issues: 8
size_kb: 74672
language: "C++"
created: "2026-08-20"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134456771032850675"]
fetched_at: "2026-12-21T13:16:33.465216+00:00"
---

# NInfer-all

## 出来ること

- READMEによると、NVIDIA GPU上で言語モデルを推論するC++/CUDAエンジン。OpenAI、Anthropic、llama.cppのAPIを提供し、対応モデルを最大8 GPUに分割できる。専門家重みをRAMまたはディスクに置く構成も説明している。

## 目的・背景

- GPUメモリが限られる環境でのローカル推論を想定。READMEではQwen4-35B-A3Bの速度を特定の量子化・ドラフト設定で報告している。独立した実測値としては扱わない。

## 依存関係

- C++/CUDAとNVIDIA GPUを使用。CUDAの必要バージョンや追加ライブラリの一覧は添付範囲では不明。

## 実行条件

- READMEはLinuxとWindowsを挙げ、RAMまたはディスクへの重み配置により8 GBのGPUメモリから開始できると説明する。必要容量はモデルと設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startとChoose a modelから対象モデルの手順を確認する。GPUメモリに合わせて重みの配置を選び、HTTP APIの文書で接続方法を確認する。具体的な実行コマンドは添付範囲にない。

## 変更履歴

- 2026-12-22: 初回登録
