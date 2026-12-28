---
name: "LoopMax"
genre: "coding-agent"
url: "https://github.com/haiquanlu/LoopMax"
repo: "haiquanlu/LoopMax"
license: "Apache-2.0"
stars: 78
language: "Python"
created: "2026-12-04"
updated: "2026-12-11"
forks: 11
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 4908
archived: false
flags: ["unverified"]
risk_notes: "速度向上の数値はREADME記載の論文著者による報告であり、ここでは独立に再現していない。利用する基盤モデルやデータセットの条件・利用規約は各配布元で別途確認が必要。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130499187649188196"]
fetched_at: "2026-12-28T21:19:35.477359+00:00"
---

# LoopMax

## 出来ること

- ループ型Transformer向けに、ターゲットモデルの重みとKVキャッシュを利用するドラフターで複数トークンを提案し、浅い検証パスを使ってデコードする仕組みを提供する。READMEはTransformersでの生成、SGLang経由のサービング、ドラフター学習・エクスポート、ベンチマーク手順を掲載している。

## 目的・背景

- READMEによると、ループ型Transformerは1つの層スタックをトークンごとに複数回適用するため、コンパクトだがデコードが遅い。LoopMaxはこの構造に合わせた投機的デコード方式として説明されている。README記載の最大9.9倍等の速度値は著者報告であり、条件はREADMEのベンチマーク節に記載されている。

## 依存関係

- READMEの手順ではPython 3.11の仮想環境を作成して `pip install .` を実行する。SGLangサービングはREADME記載のv0.5.23を対象とする。学習・評価ではPyTorch、torchrun、および記載の基盤モデルやデータセットを利用する。個々の依存パッケージの完全なバージョン一覧はこのREADME本文には示されていない。

## 実行条件

- READMEの学習レシピは8 GPU・global batch 64を想定し、4 GPU向けの勾配蓄積設定も示す。ベンチマークの速度表はNVIDIA H200 1台、temperature 0の条件。Transformersでの利用例とSGLang v0.5.23でのサービング例が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの基本手順は、リポジトリをcloneし、Python 3.11の仮想環境を作成して有効化し、`pip install .` を実行する。その後、例として `loopmax-generate --checkpoint haiquanlu/Ouro-2.6B-LoopMax --max-new-tokens 512 --prompt "How many positive whole-number divisors does 196 have?"` で生成する。

## 変更履歴

- 2026-12-28: 初回登録
