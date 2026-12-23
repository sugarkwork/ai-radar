---
name: "ReDiverse"
genre: "video-gen"
url: "https://github.com/H-furkan/rediverse"
repo: "H-furkan/rediverse"
stars: 66
forks: 9
open_issues: 0
size_kb: 76445
language: "Python"
created: "2026-10-11"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 34
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Machinedelusion/status/2122738284677706111"]
fetched_at: "2026-12-23T04:17:30.911671+00:00"
---

# ReDiverse

## 出来ること

- 公式READMEは、少数ステップに蒸留した画像・動画生成モデルで低下するseed間の出力多様性を補うReDiverseを説明しています。ReDiverse-FTはLoRAを短時間fine-tuneし、ReDiverse-TFは学習なしで推論時に活性化を誘導する方式です。README掲載の評価では、SDXL、SD3、Wan 2.1、MiniMax-H3についてDINO多様性の比較値が示されています。これらの機能と効果はREADMEおよび論文の著者による説明・報告で、独立実測ではありません。

## 目的・背景

- READMEによると、few-step蒸留モデルは異なる乱数seedからの出力変化が小さくなることがあり、活性化の分散が少数の方向に集中する現象を調査しています。著者らは最初のdenoising stepの特定blockで欠けた分散方向を補う方法としてReDiverseを提案しています。

## 依存関係

- README本文で、利用環境に必要なパッケージや依存関係の一覧は確認できません。

## 実行条件

- READMEにはSDXL、SD3、Wan 2.1、MiniMax-H3などの対象モデルと、モデル別の対象block・手法設定が記載されています。実行に必要なハードウェア、OS、具体的なソフトウェア版は、確認できたREADME本文からは特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから確認できる利用先は、Hugging FaceのReDiverseモデル群と、モデルごとの生成スクリプトです。具体的なインストール・実行コマンドは確認できたREADME本文に含まれていません。

## 変更履歴

- 2026-12-23: 初回登録
