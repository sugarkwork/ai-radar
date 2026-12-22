---
name: "ComfyUI-AnimateDiff-Evolved"
genre: "video-gen"
url: "https://github.com/Kosinkadink/ComfyUI-AnimateDiff-Evolved"
repo: "Kosinkadink/ComfyUI-AnimateDiff-Evolved"
license: "Apache-2.0"
stars: 3592
language: "Python"
created: "2023-08-26"
updated: "2026-07-28"
forks: 290
open_issues: 64
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 67073
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Yarad_ai/status/2134307201367896568"]
fetched_at: "2026-12-21T19:23:57.064393+00:00"
---

# ComfyUI-AnimateDiff-Evolved

## 出来ること

- ComfyUI向けのAnimateDiff統合と、AnimateDiff以外でも利用できる高度なサンプリング機能を提供するとREADMEにあります。ControlNet、SparseCtrl、IPAdapter、コンテキストウィンドウを使った長尺アニメーション、プロンプトスケジューリングなどを機能として挙げています。これらはREADMEの説明で、独立した動作検証結果ではありません。

## 目的・背景

- ComfyUIでAnimateDiffを利用し、モーションモデルや各種ノードを組み合わせてアニメーションを生成するための統合です。READMEはAnimateDiffの基本動作について、元リポジトリのREADMEとWikiを参照するよう案内しています。

## 依存関係

- ComfyUIが必要です。READMEでは、用途に応じてモーションモデルを少なくとも1つ用意するよう案内しています。ControlNet、動画入出力、IPAdapterなどの追加機能には、READMEに列挙された別のカスタムノードパックが利用できます。

## 実行条件

- READMEには対応OS、ハードウェア要件、必要VRAMの具体的な記載はありません。HotshotXL利用時はSDXLチェックポイントと指定のbeta_schedule、AnimateLCM利用時は対応するLCM LoRA・sampler・低めのCFG・少ないstepsが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerを使う場合は「AnimateDiff Evolved」を検索し、作者がKosinkadinkであることを確認してインストールします。手動の場合は、このリポジトリをComfyUIの`custom_nodes`フォルダにcloneします。続いてモーションモデルを取得し、`ComfyUI/custom_nodes/ComfyUI-AnimateDiff-Evolved/models`または`ComfyUI/models/animatediff_models`に配置します。READMEはMotion LoRAを任意としており、配置先として`ComfyUI/custom_nodes/ComfyUI-AnimateDiff-Evolved/motion_lora`または`ComfyUI/models/animatediff_motion_lora`を挙げています。

## 変更履歴

- 2026-12-22: 初回登録
