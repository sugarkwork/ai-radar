---
name: "EAGLE"
genre: "model-serving"
url: "https://github.com/SafeAILab/EAGLE"
repo: "SafeAILab/EAGLE"
license: "unknown"
stars: 2597
language: "Python"
created: "2023-12-07"
updated: "2026-02-20"
forks: 300
open_issues: 105
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 72176
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度向上値は作者側の説明で、ここでは独立検証していない。READMEのライセンスバッジはApache-2.0だが、取得済み資料ではLICENSE本文を確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/danikkk_wqs/status/2136856962134331833"]
fetched_at: "2026-12-26T19:04:45.797944+00:00"
---

# EAGLE

## 出来ること

- 大規模言語モデルの生成時に、補助的な予測を使ってデコードを高速化するEAGLE、EAGLE-2、EAGLE-3を提供。READMEによると、EAGLE-2は信頼度スコアに基づいてドラフト木を調整し、EAGLE-3は複数段の意味特徴を融合する方式。

## 目的・背景

- 大規模言語モデルの推論効率を上げるための投機的デコード手法。READMEは生成テキスト分布の一貫性を保つと説明している。

## 依存関係

- READMEのセットアップ手順ではPython仮想環境を作成し、requirements.txtから依存パッケージをインストールする。個々の依存パッケージ一覧は取得済みREADME本文に含まれていない。

## 実行条件

- READMEは学習・テスト環境の例として8基のRTX 3090 GPUを挙げ、推論デモは2基のRTX 3090、fp16、Vicuna 13Bで実施したと記載。必要条件はモデルや利用経路によって異なる可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、EAGLEディレクトリへ移動、Python仮想環境を作成・有効化して、`pip install -r requirements.txt`を実行する。その後、README掲載の対応ベースモデルとEAGLEチェックポイントを選んで推論手順へ進む。

## 変更履歴

- 2026-12-26: 初回登録
