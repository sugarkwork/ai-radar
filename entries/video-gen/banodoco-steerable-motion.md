---
name: "Steerable Motion"
genre: "video-gen"
url: "https://github.com/banodoco/Steerable-Motion"
repo: "banodoco/Steerable-Motion"
license: "Apache-2.0"
stars: 974
language: "Python"
created: "2023-11-11"
updated: "2026-12-24"
forks: 48
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 192232
archived: false
flags: ["unverified"]
risk_notes: "READMEは動きや仕上がりについて作者の説明として記述しており、独立した実測結果ではない。README自身も試行錯誤が必要で、すべての入力に適するわけではないと説明している。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136341169085051228"]
fetched_at: "2026-12-25T17:16:39.647510+00:00"
---

# Steerable Motion

## 出来ること

- ComfyUIで複数の画像をアンカーとして使い、画像間を移動する動画生成向けのカスタムノードとワークフローを提供する。READMEでは、WanのワークフローはVACEでアンカー画像と前の画像からの続きの区間を生成して最後に連結すると説明。AnimateDiffのワークフローはIP-AdapterとSparseCtrlを組み合わせ、画像への追従度や動きの異なる5種類の作例を含む。動きや仕上がりに関する評価は作者の説明で、独立実測ではない。

## 目的・背景

- テキストからの動画生成とは異なり、入力画像と設定を調整しながら画像間の動きを作る、作者の表現による「artistic tool」として説明されている。READMEは、入力画像や設定の相性、制約を試行錯誤で把握する必要があり、すべてのケースに適するわけではないとしている。

## 依存関係

- ComfyUIとComfy Managerが必要。ワークフローを開いた後、Comfy Managerの「Install Missing Custom Nodes」で不足ノードを導入し、必要なモデルもComfy Managerから検索・取得する手順がREADMEにある。AnimateDiffの構成はIP-Adapter、Animatediff Evolved、Advanced-ControlNet、Fizznodes、Frame Interpolation等を利用するとREADMEに記載。Wan側はComfyUI-WanVideoWrapper、VACEおよびWan関連の作業を基盤としていると記載されている。

## 実行条件

- ComfyUI上での利用を前提とし、Comfy Managerから不足カスタムノードと必要モデルを導入する。READMEには対応OS、必要VRAM、具体的なモデル一覧やバージョンの指定は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUIとComfy Managerを用意する。2. リポジトリ内のWanサンプル `demo/Vace_Travel.json` またはAnimateDiffの作例ワークフローを開く。3. Comfy Managerの「Install Missing Custom Nodes」で不足ノードを導入し、必要モデルを検索・取得する。4. 入力画像と設定を調整して生成する。READMEは設定や入力画像によって動きが変わる例を示しているが、安定した結果を得るには試行錯誤が必要としている。

## 変更履歴

- 2026-12-25: 初回登録
