---
name: "ruby-gfx900"
genre: "model-serving"
url: "https://github.com/vega-bench/ruby-gfx900"
flags: ["unverified"]
risk_notes: "性能値は作者による報告。READMEではQwen4-35B-A3B、Wave 9、MI25二枚での測定に限定される。第三者による独立再現は未確認。"
repo: "vega-bench/ruby-gfx900"
stars: 6
forks: 1
open_issues: 1
size_kb: 23319
language: "C++"
created: "2026-12-14"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134613042868453837"]
fetched_at: "2026-12-21T00:07:28.634254+00:00"
---

# ruby-gfx900

## 出来ること

- AMD gfx900向けにHIP推論エンジンを移植。GCNアセンブリによるsdot4エミュレーション、GPU間の行分割、ホストRAM上のKVキャッシュ、プロンプト検索による生成高速化を実装したと作者は説明している。

## 目的・背景

- 公式ROCmサポートが終了したgfx900世代のGPUをLLM推論に活用する。作者はMI25二枚でのコード生成・編集性能を報告している。

## 依存関係

- READMEの測定構成はROCm 6.3.4のDocker環境、Ubuntu Linux、Qwen4-35B-A3B UD-Q4_K_XLとQ8_0 MTPヘッド。

## 実行条件

- 対象はAMD Vega 10（MI25、WX 9100、Vega 56/64）。掲載ベンチマークはMI25二枚、G9_RSPLIT=0,1、G9_KV_HOST=1、Wave 9 commit 143172f。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの「Quickstart (Docker + ROCm 6.3.4)」を参照。取得済み本文には手順の詳細が含まれていないため、具体的な起動コマンドは未確認。

## 変更履歴

- 2026-12-21: 初回登録
