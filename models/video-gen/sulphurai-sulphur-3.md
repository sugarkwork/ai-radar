---
name: "Sulphur-3"
genre: "video-gen"
url: "https://huggingface.co/SulphurAI/Sulphur-3"
model: "SulphurAI/Sulphur-3"
license: "other"
downloads: 1514535
likes: 1630
created: "2026-10-31"
updated: "2026-11-21"
flags: ["unverified"]
risk_notes: "投稿者は16GB VRAMとComfyUIでの実行を述べているが、公式READMEはVRAM要件やその条件での動作を明記していない。モデルページ上ではearly accessに関するアクセス承認待ちの報告があり、利用可能性は確認できていない。ライセンスはMiniMax H3 Community Licenseで、利用条件の確認が必要。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/servasyy/status/2125216407449387469"]
fetched_at: "2026-12-15T08:38:43Z"
---

# Sulphur-3

## 出来ること

- 公式READMEはSulphur 3をMiniMax H3ベースの動画生成モデルと説明している。投稿者はNSFW向けの全量微調整モデルで、特定の表現を改善したと述べているが、その効果は独立に確認していない。

## 目的・背景

- 投稿者は、元のH3には特定の身体部位の学習データがなく調整が難しかったため、全量微調整したと説明している。これは投稿者の説明であり、公式READMEで学習データや改善効果の詳細は確認できない。

## 収録ファイル

- 公式READMEには `s3.safetensors`（推奨）、`s3_raw.safetensors`、`s3_ref2va.safetensors`、`s3_raw_lora.safetensors`、任意の `s3_corrector.safetensors`、corrector用の `S3_ComfyUI.zip` が記載されている。`quantized/` には `s3_raw_int8.safetensors`（20.9 GB）、`s3_raw_w4a8.safetensors`（11.4 GB）、`s3_w4a8.safetensors` がある。ファイル一覧の容量は公式配布ページで確認。

## 実行条件

- 公式READMEは基本モデルを通常のMiniMax H3モデルと同様に実行すると案内しているが、具体的なソフトウェア版、依存関係、VRAM要件は記載していない。correctorを使う場合は `S3_ComfyUI.zip` のノードとワークフローを使用し、correctorを `ComfyUI/models/h3_correctors/` に配置する。16GB VRAMで動作するという投稿者の主張は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの案内は、`s3.safetensors` を取得して通常のMiniMax H3モデルと同様に実行すること。低VRAM向けの量子化ファイルも `quantized/` にある。correctorは任意で、使用時は `S3_ComfyUI.zip` のノードとワークフローを使い、correctorを `ComfyUI/models/h3_correctors/` に置く。実機での動作は確認していない。

## 変更履歴

- 2026-12-15: 初回登録
