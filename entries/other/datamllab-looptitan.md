---
name: "LoopTitan"
genre: "other"
url: "https://github.com/datamllab/LoopTitan"
repo: "datamllab/LoopTitan"
license: "MIT"
language: "Python"
created: "2026-10-27"
updated: "2026-12-03"
archived: false
flags: ["unverified"]
risk_notes: "大規模分散学習の対応条件、必要ハードウェア、実際の学習での再現性は、確認したREADME本文からは特定できません。"
stars: 546
forks: 78
open_issues: 14
size_kb: 9040
commits_30d: 1
commits_90d: 57
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/NFT_Chen/status/2126310577635254767"]
fetched_at: "2027-01-02T03:33:48.755782+00:00"
---

# LoopTitan

## 出来ること

- looped mixture-of-experts（MoE）言語モデル向けのPyTorch基盤。READMEによると、ループ位置、訪問回数、訪問間で共有する要素などを一つのモデル設定で指定でき、構成ごとのパラメータ数、学習FLOPs、KV cacheをCPU上で見積もって比較できます。READMEは、公式Transformers Qwen3-MoEとの照合や、公開済みloopedチェックポイント2件の変換結果にも言及しています。これらはREADMEに記されたプロジェクト側の説明です。

## 目的・背景

- READMEは、複数のlooped MoE設計を共通の実装と設定で扱い、構成を比較するためのオープンなPyTorch基盤と説明しています。

## 依存関係

- READMEのクイックスタートはuvを使用します。Pythonからモデルを使う例ではTorch 2.14.0を示し、`uv pip install '.[data,hf]'`で追加依存関係を導入する手順を載せています。

## 実行条件

- READMEにはCPUで実行するモデル例と、CPU上で構成コストを見積もる比較コマンドがあります。大規模学習に必要なGPU、メモリ、分散環境などの条件は、確認した本文では特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```sh
git clone https://github.com/datamllab/LoopTitan && cd LoopTitan
uv sync --frozen
uv run --frozen python scripts/lineage.py
uv run --frozen python -m pytest -q
```

## 変更履歴

- 2027-01-02: 初回登録
