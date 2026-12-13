---
name: "KTransformers"
genre: "other"
url: "https://github.com/kvcache-ai/ktransformers"
flags: ["unverified"]
risk_notes: "投稿にある671Bモデルを10GB VRAMで学習する条件と4–16.1倍のスループットは、提示されたREADMEで確認できず、再現条件も不明。"
repo: "kvcache-ai/ktransformers"
stars: 19771
forks: 1624
open_issues: 576
size_kb: 75107
language: "Python"
created: "2024-07-26"
updated: "2026-12-10"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 34
commit_cadence: "weekly"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/crazyMLguy/status/2131620590478147957"]
fetched_at: "2026-12-13T03:33:22.377794+00:00"
---

# KTransformers

## 出来ること

- 公式READMEは、CPU-GPU異種計算を用いた大規模言語モデルの効率的な推論とファインチューニングを研究対象として説明している。また、LlamaFactoryと連携するSFT機能と、ハードウェア確認、インストール、設定、LoRAおよびフルファインチューニングを扱うCookbookを案内している。

## 目的・背景

- 公式READMEによると、KTransformersは大規模言語モデルの推論・ファインチューニングを効率化するための研究プロジェクト。投稿者はCPUを計算に参加させる方法で671Bモデルを10GB VRAMでファインチューニングしたと述べているが、この具体的な条件と性能値は提示されたREADMEでは確認できない。

## 依存関係

- 提示されたREADME抜粋では、具体的な依存関係は確認できない。

## 実行条件

- 提示されたREADME抜粋では、投稿にある10GB VRAM、BF16精度、2K contextでの学習条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME抜粋はSFT Cookbookを案内しているが、その具体的な手順は含まれていない。再現手順は不明。

## 変更履歴

- 2026-12-13: 初回登録
