---
name: "CineLong"
genre: "video-gen"
url: "https://huggingface.co/onevfall/CineLong"
model: "onevfall/CineLong"
license: "other"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルカードとファイル一覧を直接確認できず、重みの現時点での入手可否、チェックサム、ライセンス本文の詳細は未確認。作者READMEはLoRA重みにMiniMax H3 Community Licenseが適用されると記載しているため、利用前に対象モデルカードとライセンスを確認してください。"
downloads: 0
likes: 2
created: "2026-12-30"
updated: "2026-12-31"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ren_ai_coach/status/2138526923646980455"]
fetched_at: "2026-12-31T10:02:59Z"
---

# CineLong

## 出来ること

- 作者READMEの説明では、MiniMax-H3（FL2VA）を拡張し、長期・短期メモリと履歴検索を使って、複数チャンクにまたがる音声付き映像を生成する。推論コードとLoRA重みが案内されている。

## 目的・背景

- 作者は、複数ショットの長い映像で離れた場面の人物・声・シーンを想起し、チャンク間の動きと音声をつなぐことを目的・機能として説明している。これは作者資料の説明であり、独立した実機検証の結果ではない。

## 収録ファイル

- 作者READMEは推論コード、評価・ベンチマーク用ファイル、およびHugging Face上のLoRA重み `cinelong_full_lora.safetensors`（1.19 GB、DiffSynth-Studio BF16 LoRA）を案内している。対象Hugging Faceページのファイル一覧は直接確認できていない。

## 実行条件

- 作者READMEの推論条件はPython 3.12または3.11、PyTorch 2.4以上（CUDA 12.x）、ffmpeg、およびCineLong用DiffSynth-Studioブランチ。GDMAルーター構成にはOpenAI互換VLM APIの設定例がある。READMEの一例は `--vram-limit 64` を指定するが、全構成に共通する最低GPUメモリ要件とは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者READMEは、LoRA重みのパスとベンチマークCSVを指定する `python -m cinelong.rollout` の実行例と、APIを使わない `bash scripts/run_infer_demo.sh <LoRAのパス> <出力先>` の例を掲載している。

## 変更履歴

- 2026-12-31: 初回登録
