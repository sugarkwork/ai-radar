---
name: "VideoNeuMat"
genre: "3d-motion"
url: "https://github.com/bowenxueai/videoneumatcode"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。GPUメモリ要件は添付READMEに記載なし。 GitHub APIでライセンスを確認できていません。"
repo: "bowenxueai/videoneumatcode"
stars: 2
forks: 0
open_issues: 0
size_kb: 3508
language: "Python"
created: "2026-07-09"
updated: "2026-10-31"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134876519868600489"]
fetched_at: "2026-12-21T07:22:20.373473+00:00"
---

# VideoNeuMat

## 出来ること

- READMEによると、テキストまたは静止画から材質動画を生成し、LRMで再レンダリング可能な神経材質（BRDF＋変位）を抽出する。新規視点と再構成のレンダリングも出力する。

## 目的・背景

- SIGGRAPH 2026の研究コード。照明と視点を変化させた材質動画から、再利用可能な材質表現を得るためのパイプライン。

## 依存関係

- Wan2.1、LRM、Python環境、公開済みチェックポイントを使用。ローカル実行では生成用とLRM用の2環境が必要。重みはHugging Faceのyley/videoneumatから取得する。

## 実行条件

- クラスタではSLURMとコンテナを利用。単一GPUではrelease/run_local.shを使用できる。クラスタ用にはDISKの設定が必要。学習用レンダリングデータは配布対象外で、テキストからの材質生成には不要。独自コードとLRM重みはCC BY-NC 4.0、生成器の公開重みはApache-2.0。第三者コードとWan基盤モデルにはそれぞれのライセンスが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いリポジトリをcloneし、init/の依存環境と必要な重みを準備する。重み取得にはrelease/download_weights.shを使用する。ローカルではrelease/run_local.sh "The video clip features a close-up view of brushed metal" を実行する。軽量版は--lora、静止画入力は--i2v material.jpg "<prompt>"を指定する。詳細はrelease/README.mdを参照。

## 変更履歴

- 2026-12-22: 初回登録
