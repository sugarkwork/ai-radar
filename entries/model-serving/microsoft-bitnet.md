---
name: "bitnet.cpp"
genre: "model-serving"
url: "https://github.com/microsoft/BitNet"
repo: "microsoft/BitNet"
license: "MIT"
stars: 42968
language: "C++"
created: "2024-08-05"
updated: "2026-07-27"
forks: 4079
open_issues: 384
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8729
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・省電力値は同リポジトリの報告であり、独立実測ではない。提示されたREADME抜粋ではOS・依存関係・実行条件の該当記述を確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123703668738318369"]
fetched_at: "2026-12-25T17:22:11.010888+00:00"
---

# bitnet.cpp

## 出来ること

- 1.58-bitモデル向けの推論フレームワークで、CPUとGPU向け最適化カーネルを提供するとREADMEは説明している。公式対応モデルとしてBitNet-b1.58-2B-4Tと2種の埋め込みモデルを掲載し、モデルごとのCPUアーキテクチャおよびI2_S/TL1/TL2カーネル対応表を示す。READMEはCPUでの速度向上と消費電力削減も報告しているが、これらはリポジトリ記載の主張である。

## 目的・背景

- 1-bit LLMをCPU/GPU上で推論するための公式フレームワークとして紹介されている。READMEはエッジ推論の効率化を目的として掲げている。

## 依存関係

- 提示されたREADME抜粋では具体的な依存関係を確認できない。

## 実行条件

- READMEはCPUまたはGPUでのビルド・実行案内を示す。OS、必要なツールチェーン、GPU要件などの具体的条件は提示されたREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Build from source」案内からCPU向け手順へ進む。GPU向けにはREADMEが案内する公式GPU推論カーネルの説明を参照する。具体的なコマンドは提示されたREADME抜粋に含まれていない。

## 変更履歴

- 2026-12-25: 初回登録
