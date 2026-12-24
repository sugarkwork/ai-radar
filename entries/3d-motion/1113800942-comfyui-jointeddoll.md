---
name: "ComfyUI-JointedDoll"
genre: "3d-motion"
url: "https://github.com/1113800942/ComfyUI-JointedDoll"
repo: "1113800942/ComfyUI-JointedDoll"
license: "AGPL-3.0"
stars: 12
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
forks: 4
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 133526
archived: false
flags: ["unverified"]
risk_notes: "機能・品質・追跡の説明はREADMEの記述に基づき、独立した実機検証は未実施。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2135823506063638637"]
fetched_at: "2026-12-24T03:46:50.931520+00:00"
---

# ComfyUI-JointedDoll

## 出来ること

- 動画または画像の人物をボールジョイント人形に置き換えるComfyUIノード群。動画処理では人物の追跡・ポーズ推定から人形映像の生成まで行い、元動画の音声も保持するとREADMEに記載。人物ごとの番号と色をカット後も維持する機能や、背景・人形の外観・表示対象の設定がある。

## 目的・背景

- 元の人物の動きを保ちながら、映像内の人物を人形表現に変換する用途。READMEは動画と静止画の両方を案内している。

## 依存関係

- ComfyUI組み込みのSAM 3D Bodyノードが必要。READMEではComfyUI 0.47以降を推奨し、必須モデルとしてsam3.1_multiplex_fp16.safetensorsとsam_3d_body_dinov3_bf16.safetensorsを挙げる。MoGeモデルはカメラ角度設定用の任意依存。追加Pythonパッケージは不要と記載。

## 実行条件

- READMEの記載ではComfyUI 0.49、Windows、NVIDIA GPUでテスト済み。VRAM 16 GB以上を推奨。Macは未テスト。ComfyUI 0.45未満では動画全体をメモリに保持すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUI/custom_nodes/へ配置し、表記された必須モデルを取得してComfyUIを再起動する。Templates → ComfyUI-JointedDoll → JointedDoll_videoから例ワークフローを開く。

## 変更履歴

- 2026-12-24: 初回登録
