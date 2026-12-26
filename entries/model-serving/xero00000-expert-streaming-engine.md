---
name: "Expert Streaming Engine (ESE)"
genre: "model-serving"
url: "https://github.com/xero00000/expert-streaming-engine"
repo: "xero00000/expert-streaming-engine"
license: "MIT"
stars: 36
language: "C++"
created: "2026-07-16"
updated: "2026-12-26"
forks: 4
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 148175
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値・機能説明はプロジェクト側の記載。独立した検証結果は確認できていない。添付READMEの内容が末尾で途切れているため、そこに記載されていた可能性のある追加条件は確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2136690614255374741"]
fetched_at: "2026-12-26T14:37:36.776630+00:00"
---

# Expert Streaming Engine (ESE)

## 出来ること

- READMEでは、NVIDIA GPU・システムRAM・NVMe SSDを使うローカル推論エンジンおよびデスクトップアプリと説明されている。CPU-only packagesも提供すると記載。READMEに掲載された性能値や対応範囲はプロジェクト側の主張で、独立検証は未確認。

## 目的・背景

- READMEは、MoEモデルの専門家重みや長いKVキャッシュをVRAMだけに保持する際の容量制約を背景として挙げ、VRAM・RAM・NVMe SSDを組み合わせる構成を説明している。

## 依存関係

- README本文で基盤としてik_llama.cppとllama.cppを挙げている。その他の依存関係は添付READMEの確認範囲では不明。

## 実行条件

- READMEはNVIDIA GPU・システムRAM・NVMe SSDを利用する構成と、CPU-only packagesの提供を記載している。具体的な対応OS、最低要件、依存バージョンは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは導入案内としてdocs/START_HERE.mdを案内している。添付READMEには手順本文が含まれていないため、具体的なセットアップ手順はここでは確認できない。

## 変更履歴

- 2026-12-26: 初回登録
