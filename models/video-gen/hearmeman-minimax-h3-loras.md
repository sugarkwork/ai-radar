---
name: "Hearmeman MiniMax-H3 NSFW LoRAs"
genre: "video-gen"
url: "https://huggingface.co/Hearmeman/minimax-h3-loras"
model: "Hearmeman/minimax-h3-loras"
license: "other"
flags: ["unverified"]
risk_notes: "投稿のHMNSFW AIO（V2、0.62GB、Euler/18 steps/Shift 12等）の説明は、現行READMEの版と一致しない。配布元はV2を310 MB、V2.5を86 MB、V3を621 MB、V4を596 MBと掲載し、それぞれ異なる設定を案内している。作者の性能評価や学習データ説明は独立検証されていない。利用条件はMiniMax H3 Community Licenseに従うとされるが、具体的な許諾範囲はライセンス本文で確認が必要。"
downloads: 135428
likes: 206
created: "2026-08-18"
updated: "2026-12-23"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2124063819953750211"]
fetched_at: "2026-12-26T11:16:36.149505+00:00"
---

# Hearmeman MiniMax-H3 NSFW LoRAs

## 出来ること

- MiniMax H3向けの動画モーション用・人体形状用LoRAを配布。READMEにはComfyUIでの利用を想定したファイル一覧と、版ごとのトリガー語、推奨強度、設定例がある。

## 目的・背景

- 配布者は、本リポジトリをCivitAI上の自身のLoRAのミラーとして説明している。ファイルをアカウントなしのresolve URLで取得できるようにする目的も記載されている。

## 収録ファイル

- README掲載の例として、HMNSFW V4（596 MB）、HMNSFW V3 / Extreme Realism（621 MB）、HMNSFW V2.5（86 MB）、HMNSFW V2（310 MB）など。README上でV4が現行モーションアダプター、V3が前版と説明されている。

## 実行条件

- MiniMax H3ベースモデルとLoRA対応の生成環境が必要。READMEはComfyUIを案内し、RunPodテンプレートの利用方法にもリンクしている。版によって推奨モデル形式、サンプラー、スケジューラー、ステップ数、Turbo LoRA併用可否が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対象版のLoRAを選び、README記載のトリガー語・強度・設定を適用する。例：HMNSFW V3はトリガー語なし、強度0.6–1.0、Euler/Beta/18 stepsを推奨し、Turbo LoRAも動作すると記載。これは配布者の記述で、独立した実機検証結果ではない。

## 変更履歴

- 2026-12-26: 初回登録
