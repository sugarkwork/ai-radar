---
name: "procgen-kit"
genre: "agent-framework"
url: "https://github.com/wrong-nebula/procgen-kit"
repo: "wrong-nebula/procgen-kit"
stars: 30
forks: 2
open_issues: 0
size_kb: 6212
language: "Python"
created: "2026-11-23"
updated: "2026-11-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131245088734896247"]
fetched_at: "2026-12-27T20:41:04.232743+00:00"
---

# procgen-kit

## 出来ること

- 言語モデルがPythonのkit builderを作成し、C++20コアがパラメトリックなジオメトリグラフに変換して検査・レンダリングする構成です。READMEでは、閉じたmanifoldメッシュ、制御値の範囲、パーツ間の接触、衝突などの検査を説明しています。エージェントループには編集・プレビュー・検査のツールがあり、進化ループはLLM呼び出しなしで形状の調整を行うと記載されています。

## 目的・背景

- パラメトリックな3Dキットを生成し、形状や接触などの検査を反復して通すためのツールキットです。READMEは、モデルが検査結果を使って修正を進められる構成と、複数の例キットを掲載しています。

## 依存関係

- README記載の基本要件はCMake 3.24以降、C++20コンパイラ、Python 3.10以降、numpy、pillowです。MuJoCo検査にはuvが必要で、DepthPro2-SおよびDINOv2ツールにはtorchが必要です。モデル利用にはOpenRouterまたはOpenAIのキー、あるいはローカルモデルサーバーが必要です。

## 実行条件

- READMEではLinuxでgcc 12以降、macOSでclangを例示しています。最初のビルドはリポジトリのルートからCMake preset `release`を使います。ローカルモデルには32kトークン以上のコンテキストを推奨する記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`procgen`ディレクトリでrelease presetをビルドしてから、同梱のキットJSONを`pgm render`でレンダリングする流れです。独自キットは`examples/starter/bollard.py`を実行し、`verify_round.py`で検査・レンダリングします。

## 変更履歴

- 2026-12-27: 初回登録
