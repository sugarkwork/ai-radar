---
name: "V100 Mega Speed Honeypot V-8: DeepSeek-V4.1-Flash-1214 on eight V100-SXM2 32 GB cards"
genre: "model-serving"
url: "https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4"
repo: "ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4"
license: "Apache-2.0"
stars: 46
language: "Python"
created: "2026-11-03"
updated: "2026-12-28"
forks: 5
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 28
size_kb: 16819
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2137483954584187199"]
fetched_at: "2026-12-28T16:16:24.259746+00:00"
---

# V100 Mega Speed Honeypot V-8: DeepSeek-V4.1-Flash-1214 on eight V100-SXM2 32 GB cards

## 出来ること

- READMEによると、8枚のTesla V100-SXM2 32 GB上でDeepSeek-V4.1-Flash-1214をPP2×TP4構成で実行し、vLLM互換APIを提供する。導入スクリプトはエンジンとカーネルをビルドし、モデルを取得して起動・スモークテストを行う。

## 目的・背景

- DeepSeekの4-bit expertsを8枚のカードに収めるため、READMEでは独自EXL3量子化と既存形式を組み合わせたモデルを使うと説明している。

## 依存関係

- README記載の構成はUbuntu 24.04、NVIDIAドライバー550〜580、8枚のV100-SXM2 32 GB、4枚ずつのNVLinkボード2基。導入スクリプトがコンパイラー、Pythonパッケージ、エンジン、モデルを取得・構築する。

## 実行条件

- READMEの最短手順はaptパッケージを導入後、scripts/install.shを実行する流れ。必要ディスク容量は約382 GBと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Ubuntu 24.04でREADME記載のgitとaptパッケージを導入し、リポジトリをcloneしてscripts/install.shを実行する。READMEはこのスクリプトが環境確認、コンパイラー・エンジン・モデルの導入、起動、スモークテストを行うと説明している。

## 変更履歴

- 2026-12-28: 初回登録
