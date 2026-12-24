---
name: "Sneo"
genre: "coding-agent"
url: "https://github.com/oscarsantanaarias/Sneo"
flags: ["unverified"]
risk_notes: "投稿者はRTX 3090上でMuse Glimmer 1.5 30Bのゲーム編集が563 tok/sだったと述べている。READMEの同モデルのCode値は257 tok/sで、READMEは同一プロンプト・temperature 1などの測定条件を記載しているが、投稿のゲーム編集タスクとの条件差は確認できない。563 tok/sの再現性や独立検証は未確認。"
repo: "oscarsantanaarias/Sneo"
stars: 54
forks: 6
open_issues: 0
size_kb: 3563
language: "C++"
created: "2026-11-11"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2135869988481429729"]
fetched_at: "2026-12-24T01:59:58.261794+00:00"
---

# Sneo

## 出来ること

- READMEによると、ローカルモデルを使うデスクトップアプリとコーディングエージェントを提供する。エージェントはプロジェクトの読み取り、検索、編集、実行を行い、変更を並べて表示する。IDА・Ghidraを使ったリバースエンジニアリング、複数エージェント、複数モデルやPC間での共有、スマートフォンからの利用、コードのファインチューニングも説明されている。

## 目的・背景

- READMEは、モデルの一部がビデオメモリに収まらない場合にRAM・CPU・SSDも使い、GGUFを変換せず直接読み込むエンジンとして説明している。READMEの速度表では、RTX 3090 24 GB上のMuse Glimmer 1.5 30B（INT4-Q4_K）のCode値は257 tok/s。投稿の563 tok/sというゲーム編集の値とは測定内容や条件が同じか確認できず、投稿者の報告として扱う。

## 依存関係

- README記載の最低要件は、NVIDIA GPU 8 GB以上（GTX 10シリーズ以降）、またはAMD Radeon 8 GB以上とAMD HIP SDK。GPUなしではCPU実行となり大幅に遅くなる。CPUはAVX2対応、RAMは32 GB以上、SSDは高速なものが必要とされる。

## 実行条件

- Windows向けの手順としてREADMEは`start.bat`を案内している。初回起動時に不足ファイルをダウンロードする。ソースからエンジンだけをビルドする場合はVisual Studio 2026とC++17が記載されている。初回のモデル読み込みではGPUカーネル構築に1〜2分かかる場合がある。

対応言語: READMEは英語またはスペイン語での利用を記載。対応範囲が全機能に及ぶかはREADMEだけでは特定できない。（出典: https://github.com/oscarsantanaarias/Sneo）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Releasesからzipをダウンロードして展開し、`start.bat`を実行する。モデルメニューで「Get models」を選んでモデルを取得する。既存のGGUFファイルやOllamaモデルも配置場所から利用できるとREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
