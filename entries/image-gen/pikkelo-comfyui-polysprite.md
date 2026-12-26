---
name: "ComfyUI-Polysprite"
genre: "image-gen"
url: "https://github.com/pikkelo/ComfyUI-Polysprite"
repo: "pikkelo/ComfyUI-Polysprite"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 10481
archived: false
flags: ["unverified"]
risk_notes: "README記載のRTX 3090での処理時間・比較結果は作者側の報告で、独立実測ではない。添付READMEは途中で切れているため、確認できた範囲に限って記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136673358511276158"]
fetched_at: "2026-12-26T04:23:38.533624+00:00"
---

# ComfyUI-Polysprite

## 出来ること

- ComfyUI向けのAnimaノードとワークフローを提供。READMEでは、256×256のネイティブピクセルスプライト生成、透過切り抜き、キャラクターの正面Tポーズ、6方向の3Dメッシュペイント、パレットやグリッド制御を紹介している。

## 目的・背景

- Animaの潜在表現からピクセルスプライトやアルファを扱い、完成画像への後処理だけに頼らない生成・透過処理を行うワークフローとして説明されている。

## 依存関係

- ComfyUIに本リポジトリをcustom_nodes/ComfyUI-Polyspriteとして配置する。ワークフローに応じてAnima Turbo v1.1、Qwen3、Qwen Image VAE、PolyspriteのLoRA・アダプター・デコーダーを使用。Front T-PoseにはComfyUI-Anima-Ref-Adapterも必要とREADMEに記載。

## 実行条件

- ComfyUIを再起動後、example_workflows内のJSONをキャンバスに読み込む手順が案内されている。欠けているモデルはComfyUIのmissing-model dialogから取得し、Anima Turbo v1.1とQwen3、指定されたQwen Image VAEは別途入手する説明。READMEで具体的なOS要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/ComfyUI-Polyspriteへ配置してComfyUIを再起動。2. example_workflowsから使うワークフローをキャンバスへ読み込む。3. 不足モデルを取得する。Front T-Poseでは追加のComfyUI-Anima-Ref-Adapterも導入する。

## 変更履歴

- 2026-12-26: 初回登録
