---
name: "Steppe-Wan2.1"
genre: "video-gen"
url: "https://huggingface.co/TensorForger/Steppe-Wan2.1"
model: "TensorForger/Steppe-Wan2.1"
license: "mit"
flags: ["unverified"]
risk_notes: "「90%の用途でベースモデル相当の品質」などの品質評価は配布者の説明。ベンチマークも配布者掲載の条件・比較結果で、独立再現は未確認。"
downloads: 17939
likes: 51
created: "2026-11-21"
updated: "2026-11-22"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2124415861566140619"]
fetched_at: "2026-12-26T22:56:21Z"
---

# Steppe-Wan2.1

## 出来ること

- Wan 2.1 VAEの潜在表現をアップスケールし、画像・動画の解像度を2倍にする。動画では潜在フレーム補間によるフレームレート2倍にも対応し、空間・時間の拡大を同時に行える。シャープさの調整にはhff設定を使う。配布者は、処理後の潜在表現をVAEで直接デコードし、元の生成モデルによる追加サンプリングを行わない方式と説明している。

## 目的・背景

- 画像・動画生成後の潜在表現を、別の高解像度生成パスやプロンプトを使わずに拡大するための生成型latent upscalerとして公開されている。品質や速度に関する記述は配布者の説明・掲載ベンチマークに基づく。

## 収録ファイル

- 配布ページには、200M 1-step（222M parameters）、200M base（222M parameters）、20M 1-step（19.5M parameters）のsafetensorsモデルが掲載されている。ファイルはいずれもbfloat16と説明されている。

## 実行条件

- ComfyUIではComfyUI-Steppeカスタムノードを導入し、Wan 2.1 VAEまたは互換性が配布ページに記載されたVAEを使用する。配布者はWan 2.1、Wan 2.2 A14B、Qwen-Image／Qwen-Image-Edit、Krea 2を対応対象として記載。Wan 2.2 TI2V 5BやFLUX、SD3、SDXLなど他のVAEは非対応としている。GPU要件の最低値は配布ページで確認できず、掲載ベンチマークはRTX 5090での測定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUI-Managerで「Steppe」を検索してインストールするか、ComfyUI環境で `comfy node install steppe` を実行し、再起動する。ワークフローは `KSampler → Steppe Upscale Latent → VAE Decode`。モデルを手動配置する場合は `ComfyUI/models/latent_upscale_models` に置く。2倍処理を2回つなぐと4倍にできる。

## 変更履歴

- 2026-12-26: 初回登録
