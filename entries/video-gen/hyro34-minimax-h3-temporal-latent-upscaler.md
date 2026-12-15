---
name: "MiniMax H3 Temporal Upscaler"
genre: "video-gen"
url: "https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler"
repo: "HyRo34/Minimax-H3-Temporal-Latent-Upscaler"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEに記載された画質改善、処理時間、VRAM使用量などの性能値は独立検証していない。ライセンスは確認できていない。 GitHub APIでライセンスを確認できていません。"
stars: 20
forks: 0
open_issues: 0
size_kb: 14744
language: "Python"
created: "2026-11-21"
updated: "2026-12-14"
archived: false
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/hiwise_aigc/status/2132656893885591652"]
fetched_at: "2026-12-15T03:36:56.322561+00:00"
---

# MiniMax H3 Temporal Upscaler

## 出来ること

- READMEによると、MiniMax H3向けにlatent上で時間方向の拡大・動きの検出と補正を行うComfyUIノード群です。静かな区間を1x、高速動作区間を最大4xに適応処理する機能や、動作区間を切り出してPass 2で修復するワークフローが説明されています。これらの機能・効果はREADMEの記述であり、独立した実測結果ではありません。

## 目的・背景

- READMEは、MiniMax H3の動画VAEが時間方向に4x圧縮することで、速い動きにブレや残像が生じる課題を挙げ、latent空間での処理を目的として説明しています。

## 依存関係

- 基本のサンプルワークフローはComfyUI Core v0.48+のみ。統合・高品質ワークフローにはComfyUI-GGUFとrgthreeが必要とREADMEにあります（RTX VSRは任意）。時間アップスケーラ重みのほか、READMEは空間アップスケーラとVAEの配置先も案内しています。

## 実行条件

- README記載の導入対象はComfyUIです。RTX 4060 8 GBでの処理時間例や8 GB VRAM向けのOOM対策もREADMEに記載されていますが、実行環境や性能値は独立検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `ComfyUI/custom_nodes/` で `git clone https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler.git` を実行。
2. [BobMcoy/MinimaxH3_Temporal_Upscaler4x](https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x)からV2重みを取得し、README指定のファイル名で `ComfyUI/models/h3_temporal_models/` に配置。
3. ComfyUIを再起動し、`workflows/` 内のワークフローを読み込む。

## 変更履歴

- 2026-12-15: 初回登録
