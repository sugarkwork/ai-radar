---
name: "capy-flash"
genre: "model-serving"
url: "https://github.com/ValerioDolci/capy-flash"
repo: "ValerioDolci/capy-flash"
license: "Apache-2.0"
stars: 209
language: "C++"
created: "2026-09-24"
updated: "2026-12-20"
forks: 28
open_issues: 13
commits_30d: 43
commit_cadence: "daily"
commits_90d: 100
size_kb: 42143
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134602974378832352"]
fetched_at: "2026-12-21T01:17:56.028644+00:00"
---

# capy-flash

## 出来ること

- Linux向けの推論サーバー。READMEではQwen3.8系、Qwen4-35B-A3B、Inkling 2 Mini、NemoChonk Nano、Muse Glimmer 1.5をコンシューマー向けGPUで動かし、OpenAI互換およびAnthropic互換のHTTP APIをエージェントツールへ提供すると説明しています。モデルごとの対応条件は異なります。

## 目的・背景

- READMEによると、エージェント利用を想定した推論サーバーで、ターン間のprefix cache、アイドル状態の会話をRAM（任意でディスク）へ移す機能、会話に追従するexpert cacheを備えます。記載のベンチマークは単一マシンでの測定とされています。

## 依存関係

- NVIDIA GPU向け。README記載の前提はCUDA 13.1対応ドライバー（R580以降）で、リリース利用にはCUDA Toolkit不要、ビルドにはCUDA 13.1が必要です。

## 実行条件

- README記載の基本条件はLinux x86_64、sm_120対応のNVIDIA GPU、GPUあたりVRAM 16 GB以上。Flash-NextとNemoChonk Nanoは追加のRAMおよびCPU命令要件があります。必要量はモデルごとに異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのモデル選択表では、インストーラーのモデル指定例としてQwen3.8-27B（2枚構成）に`--model 27b`、NemoChonk Nanoに`--model nemochonk-nano`などを掲載しています。コマンド全体や前後のセットアップ手順は、提供されたREADME本文の範囲では確認できません。

## 変更履歴

- 2026-12-21: 初回登録
