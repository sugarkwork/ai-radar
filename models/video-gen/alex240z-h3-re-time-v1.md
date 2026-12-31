---
name: "H3-Re-Time-v1"
genre: "video-gen"
url: "https://huggingface.co/Alex240z/H3-Re-Time-v1"
model: "Alex240z/H3-Re-Time-v1"
license: "other"
downloads: 360
likes: 5
created: "2026-11-26"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "LoRAのライセンス欄は「other」だが、確認したモデルカードには具体的な利用許諾条件の記載がない。利用条件は不明。効果とGPU要件は作者の説明で、独立した実測・再現性は未確認。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2125885007516590390"]
fetched_at: "2026-12-31T07:33:10.123326+00:00"
---

# H3-Re-Time-v1

## 出来ること

- MiniMax H3向けに、1 latent = 1 pixel frameとなるフレーム単位の時間方向に圧縮しない処理を行うためのLoRA。作者は、重なり合うローリングウィンドウでの復元・リタイミングに使い、チャンク単位のdenoiseやconditioningを設定できると説明している。LoRAはTurbo系LoRAとの併用を想定し、final_layerの重みを除外したとの説明がある。これらの効果・互換性は作者の記載で、独立検証は未確認。

## 目的・背景

- 作者によると、標準のMiniMax H3はピクセルフレームをまとめてvideo latentに格納する。H3-Re-Time-v1は単一フレームVAE latentを使う均一なフレーム間隔の処理向けに、MiniMax H3（fl2va）のattention、AdaLN、MLPブロックを対象とするrank-16 LoRAとして作成された。境界付近のちらつきやゴーストを減らすという説明は作者の主張であり、独立実測ではない。

## 収録ファイル

- Hugging Faceのモデル配布ページで `H3-Re-Time-v1.safetensors` を案内。対応するGitHubリポジトリにはComfyUIカスタムノードと `H3-Re-Time-WF.json` の例示ワークフローがある。

## 実行条件

- ComfyUI、MiniMax H3モデル、対応する `ComfyUI-H3-ReTime` カスタムノードが必要。作者はVAEに `minimax_h3_image_vae_fp16.safetensors`、LoRA strength 1.0、frame_spacing 1.0、commit_frames 4、context_before/after 2を推奨。ノード側READMEは依存関係としてopencv-pythonとnumpyを記載し、batch_size自動設定について8–32 GB GPUを挙げているが、これは作者の説明で動作保証ではない。LoRA自体のライセンス条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の手順: 1) `ComfyUI-H3-ReTime` を `ComfyUI/custom_nodes/` に配置してComfyUIを再起動。2) LoRAを `ComfyUI/models/loras/` に配置し、MiniMax H3と併用してstrength 1.0で読み込む。3) GitHubの `H3-Re-Time-WF.json` をComfyUIに読み込む。カスタムノードREADMEには、推奨VAE、ローリングウィンドウ設定、チャンクごとのdenoiseやconditioning設定例も記載されている。

## 変更履歴

- 2026-12-31: 初回登録
