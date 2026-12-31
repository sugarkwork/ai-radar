---
name: "RBA-MAGI-2"
genre: "video-gen"
url: "https://github.com/DAGroup-PKU/RBA-MAGI-2"
flags: ["unverified"]
risk_notes: "ライセンスはREADMEに「MAGI Community」と表示されるが、提示資料に利用条件の本文がなく、条件を確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "DAGroup-PKU/RBA-MAGI-2"
stars: 23
forks: 5
open_issues: 1
size_kb: 4317
language: "Python"
created: "2026-12-28"
updated: "2026-12-30"
archived: false
license: "unknown"
commits_30d: 21
commits_90d: 21
commit_cadence: "daily"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/aiaicreate/status/2138240432123572409"]
fetched_at: "2026-12-31T06:42:38.608138+00:00"
---

# RBA-MAGI-2

## 出来ること

- 482Bパラメータの音声・動画拡散Transformer MAGI-2向けのマルチアーキテクチャ推論エンジン。READMEはB300、RTX PRO 6000、H100/H200向けバックエンドと、テキストからの動画生成実行例を掲載している。性能数値や画質評価はREADMEに記載されたプロジェクト側の報告で、独立検証はしていない。

## 目的・背景

- READMEによると、SandAI-org/MAGI-2（commit bb7cae9）を基に、ResearchBoost-Agentで構築した高速化推論エンジン。

## 依存関係

- READMEの基本手順は `pip install -r requirements.txt`。B300では追加で `requirements-b300.txt` が必要で、記載上 `flash-attn-4==4.0.0b20` を含む。`cache-dit==1.5.1` は `--b300-step-cache s8_legacy` の場合のみ必要。チェックポイントとしてMAGI-2本体に加え、テキストエンコーダーと動画・音声VAEの取得手順がある。

## 実行条件

- READMEに記載されたバックエンドは、8基のNVIDIA B300/B200、RTX PRO 6000 96GB（1基または8基）、および1/2/4/8基のH100/H200。B300の参照環境はPyTorch 2.11、CUDA 13.0、FlashAttention 2.8.3.post1とFA4。PRO 6000の1基構成 `in_memory` はVRAM約80 GiBとホストRAM 260 GB以上と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのB300例では依存関係を導入し、チェックポイントを取得した後、`torchrun --nproc_per_node=8 inference/pipeline/entry.py --kernel-backend b300 --b300-step-cache agy_hybrid --sparse protect --b300-fa4-rebalance v5 --prompt "a red fox running across fresh snow at sunrise" --seconds 10 --resolution 720p --fps 25 --output output/` を実行する。実際の構成に対応するバックエンドと重みを選ぶ必要がある。

## 変更履歴

- 2026-12-31: 初回登録
