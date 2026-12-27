---
name: "autoresearch-mlx"
genre: "coding-agent"
url: "https://github.com/trevin-creator/autoresearch-mlx"
repo: "trevin-creator/autoresearch-mlx"
license: "MIT"
stars: 1924
language: "Python"
created: "2026-03-08"
updated: "2026-07-02"
forks: 382
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値・実験結果は作者による報告で、独立検証は未確認。READMEでは単回実験のval_bpbに約0.03の揺れがあると説明している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131904386225860915"]
fetched_at: "2026-12-27T08:17:13.707102+00:00"
---

# autoresearch-mlx

## 出来ること

- Apple Silicon向けMLX版の自律学習実験ループ。エージェントがtrain.pyを変更し、固定時間の学習を実行してval_bpbを評価し、改善時は変更を残し、そうでなければgitで差し戻す構成。任意のrigor.pyでは複数seedとbootstrapによる判定を行うとREADMEに記載されています。

## 目的・背景

- KarpathyのautoresearchをApple Silicon上のMLXに移植したリポジトリです。READMEは、固定時間内により多くのoptimizer stepを実行できる小型モデルが有利になる場合や、ハードウェア間で有効な設定が異なる場合を、実験ループで調べる例を説明しています。

## 依存関係

- README記載の実行要件はApple Silicon Mac、Python 3.10以上、uvです。MLXを使用し、PyTorchおよびCUDAは不要とされています。

## 実行条件

- READMEのQuick startではuv sync、uv run prepare.pyでのデータ・tokenizer準備、uv run train.pyでの実験実行を案内しています。通常の実験は学習5分にcompile・評価時間が加わり、合計約6〜7分と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Apple Silicon MacにPython 3.10以上とuvを用意する。2. uv syncを実行する。3. uv run prepare.pyで一度だけデータとtokenizerを準備する。4. uv run train.pyで実験を実行する。5. Claude Codeまたは別のcoding agentにprogram.mdを読ませ、実験ループを進める。READMEはrigor.py run "変更内容"による複数seed評価も案内しています。

## 変更履歴

- 2026-12-27: 初回登録
