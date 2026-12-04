---
name: "ComfyUI-piFlow"
genre: "video-gen"
url: "https://github.com/Lakonik/ComfyUI-piFlow"
repo: "Lakonik/ComfyUI-piFlow"
license: "Apache-2.0"
stars: 511
language: "Python"
created: "2025-11-07"
updated: "2026-11-23"
forks: 42
open_issues: 16
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 19
size_kb: 12202
archived: false
flags: ["unverified"]
risk_notes: "READMEはモデル自体のライセンスが各モデル固有であると説明しているが、各モデルの利用条件はここでは確認していない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2126623220745060815"]
fetched_at: "2026-11-28T15:32:35.337832+00:00"
---

# ComfyUI-piFlow

## 出来ること

- ComfyUIのカスタムノードとワークフローを通じて、pi-H3、AsymFlow、pi-Flow系モデルの画像・動画生成を行う。READMEはpi-H3を2〜4ステップ生成、AsymFlowをピクセル空間での画像生成、pi-Flowを少ステップ生成として紹介している。

## 目的・背景

- pi-H3、AsymFlow、pi-Flowの各モデルファミリーをComfyUIで利用するためのカスタムノード集。

## 依存関係

- ComfyUIが必要。README記載の対応最低バージョンは0.45.0。ワークフローで使うモデルには、それぞれ個別のライセンスが適用される。

## 実行条件

- ComfyUI 0.45.0以上が必要。既存の非公式pi-H3、AsymFlow、pi-Flow拡張は互換性問題を避けるため、導入前にアンインストールするようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのcustom_nodesディレクトリで `git clone https://github.com/Lakonik/ComfyUI-piFlow` を実行し、リポジトリ内の各ワークフロー手順に従う。

## 変更履歴

- 2026-12-04: 初回登録
