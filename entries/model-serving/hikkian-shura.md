---
name: "Shura"
genre: "model-serving"
url: "https://github.com/hikkian/shura"
repo: "hikkian/shura"
license: "MIT"
stars: 5
language: "Python"
created: "2026-09-26"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 64
size_kb: 16862
archived: false
flags: ["unverified"]
risk_notes: "README記載の多くの性能・動作値は単一構成の作業ビルドでの測定であり、公開mainに未反映の機能を含む。他の構成での結果はREADMEから確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119656736311177238"]
fetched_at: "2026-11-23T03:17:03.783889+00:00"
---

# Shura

> 出典の確認日時: 2026-11-23 03:16 UTC ～ 2026-11-23 03:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Shuraは単一のゲーム用GPUを備えたPCで35BのMixture-of-Expertsコーディングモデルをローカル実行することを目指すプロジェクトです。公開mainにはCUDA向けエンジン、VRAMガード、セッション保存・復元、オンデマンド読み込みなどが記載されています。AMD向けROCm/HIPエンジン、VRAM governor、応答中断後の継続などは1.0向け作業ビルドでの機能として区別されています。READMEの性能値は特定の1台での作者測定で、他の環境での性能を示すものではありません。

## 目的・背景

- 作者は、ローカルモデルが利用者の作業に合わせて長期的に改善される仕組みを目標として掲げています。確認済み情報を扱うメモリ機能は構築済みだが既定では無効で1.0に向けた機能、ルール提案は開発中、複数試行による選択は計画、LoRA学習は研究段階とREADMEに記載されています。

## 依存関係

- READMEに記載された公開mainのエンジンは、thecodacusのllama.cpp perf forkにプロジェクト独自パッチを加えたものです。AMD向け作業ビルドでは作者のllama.cpp-shura forkをROCm/HIPで構築すると説明されています。

## 実行条件

- READMEの測定構成はRX 7800 XT 16 GB、Ryzen 5 5600、DDR4-3200 32 GB、Fedora 44、KDE/Wayland、ROCm 7.2.4です。READMEは他のGPU、CPU、メモリ速度では結果が異なり、再調整が必要としています。公開mainのエンジンはNVIDIA/CUDA向けと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの範囲では、インストールや起動の具体的なコマンド手順を確認できません。リポジトリのREADMEおよび公開mainの記載を参照してください。

## 変更履歴

- 2026-12-05: 初回登録
