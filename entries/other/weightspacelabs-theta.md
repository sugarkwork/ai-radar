---
name: "Theta"
genre: "other"
url: "https://github.com/weightspacelabs/theta"
repo: "weightspacelabs/theta"
license: "MIT"
stars: 844
language: "Python"
created: "2026-12-08"
updated: "2026-12-18"
forks: 90
open_issues: 12
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 1686
archived: false
flags: ["unverified"]
risk_notes: "提示されたREADMEは末尾で途切れているため、依存関係の完全な一覧、実行条件の全容、ライセンス本文は確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130982028048798096"]
fetched_at: "2026-12-28T02:27:38.753204+00:00"
---

# Theta

## 出来ること

- PyTorchモデルの重みを潜在表現へエンコードし、そこからモデルの重みをデコードする。READMEはモデル間の比較・改良・最適化を用途として説明している。README掲載の実験結果は作者報告で、独立実測ではない。

## 目的・背景

- テキスト、画像、コードではなくニューラルネットワーク自体から学習し、モデル重みを直接エンコード・デコードすることを目的とする。READMEによると、最大のチェックポイントは3Bパラメータで、50,000個のオープンウェイトモデルを用いて学習された。

## 依存関係

- READMEには `pip install wsl-theta` による導入例がある。依存パッケージの全一覧は提示されたREADME範囲から確認できない。

## 実行条件

- READMEはPython 3.10+を示す。Quickstart例はPyTorchのVisionTransformerを使い、パイプラインをCUDAへ移動する。カスタムLAPEと説明文の例ではHugging Face inferenceを使い、HF_TOKENが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install wsl-theta` で導入する。2. `from theta import WeightSpacePipeline` を読み込み、`WeightSpacePipeline.from_pretrained("weightspacelabs/theta-200M").to("cuda")` でパイプラインを取得する。3. 入力モデルを用意し、`pipeline.encode(input_model)` でエンコード、`pipeline.decode(encoded)` でデコードする。READMEの例では、デコード後のstate_dictを同じ構成のモデルへ `load_state_dict` している。

## 変更履歴

- 2026-12-28: 初回登録
