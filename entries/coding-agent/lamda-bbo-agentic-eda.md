---
name: "Agentic-EDA"
genre: "coding-agent"
url: "https://github.com/lamda-bbo/Agentic-EDA"
repo: "lamda-bbo/Agentic-EDA"
license: "MIT"
stars: 50
language: "C++"
created: "2026-12-18"
updated: "2026-12-22"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 36587
archived: false
flags: ["unverified"]
risk_notes: "READMEは投稿の主要な性能主張を著者らの報告として記載しているが、独立実測ではない。投稿に挙げられたDeepSeek、Kimi、MiniMax等のモデル名は提供されたREADME本文では確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2135939231050850505"]
fetched_at: "2026-12-24T10:14:03.468852+00:00"
---

# Agentic-EDA

## 出来ること

- READMEによると、LLMエージェントが既存の配置・配線エンジンに依存せず、C++の物理設計ツールを一から開発する研究プロジェクト。配置、クロックツリー合成（CTS）、配線を含むフルチップ物理設計を扱う。リポジトリには進化したツールコード、エンジニアリングガイド、評価・検証コード、成果物が含まれる。

## 目的・背景

- 既存EDAフローのパラメータ調整にとどまらず、LLMエージェントが物理設計ツール自体を開発できるかを調査する。READMEでは、7つのRISC-V設計を45nm・7nmで評価した結果として、14設計すべてで5つのPPA指標がOpenROADと商用フローを上回り、物理DRCと電気的DRV違反がゼロ、セットアップタイミングを12組で満たしたと著者らが報告している。これらはリポジトリ記載の研究結果であり、独立実測として確認したものではない。

## 依存関係

- READMEの成果物一覧には、進化した物理設計ツールがC++17・Python・Bash、ISPD 2026タイミング最適化ツールがC++20・OpenMPと記載されている。実行に必要な依存パッケージの全容は、提供されたREADME本文からは確認できない。

## 実行条件

- 提供されたREADME本文では、再現実行に必要なOS、具体的なパッケージ、ハードウェア要件、プロセスライブラリの入手条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文にはGetting Startedの見出しへのリンクがあるものの、具体的なセットアップ・実行手順は含まれていない。README本文で確認できる公開物は、`solver/v5/`のツールコード、`skills/eda-pnr-workflow/`のエンジニアリングガイド、評価・検証コード、およびRelease v1.0.0の設計成果物。

## 変更履歴

- 2026-12-24: 初回登録
