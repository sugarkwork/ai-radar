---
name: "Ideogram 4.6 Dev TurboTime"
genre: "image-gen"
url: "https://huggingface.co/akhaliq/Ideogram-4.6-dev-TurboTime"
model: "akhaliq/Ideogram-4.6-dev-TurboTime"
license: "other"
downloads: 49406
likes: 38
created: "2026-12-09"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "作者の記述では、評価は少数のプロンプト・編集例に限られ、ComfyUIでの推論は独立ベンチマークされていない。2ステップは実験的品質で、参照画像編集では意図より大きく変更される場合がある。配布物にはIdeogram 4.6およびIdeogram 4の非商用モデル契約が適用されるため、利用・再配布前に両契約とNOTICE.txtを確認すること。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/sep_is_heim/status/2135918823660527873"]
fetched_at: "2026-12-24T16:50:00Z"
---

# Ideogram 4.6 Dev TurboTime

## 出来ること

- 作者は、Ideogram 4.6 Dev向けにTurboTimeの少ステップ転送を配布し、テキストからの画像生成と参照画像を使った画像編集に利用できると説明している。4ステップを一般的な開始設定として推奨し、2ステップは実験的としている。

## 目的・背景

- 作者によると、既存のTurboTime LoRAをIdeogram 4.6 Devへ転送し、Diffusers用LoRAとして再構成したコミュニティ実験。追加学習や蒸留は行っていない。少ない推論ステップでも有用な出力を保つことを狙う。

## 収録ファイル

- 作者の記載では、統合済みBF16 ComfyUI用変換モデル（約18.56 GB）、ComfyUI配置用LoRA（約846.8 MB）、Diffusers用LoRA（約927 MB）、2・4ステップのComfyUIワークフロー、検証マニフェスト、評価スクリプトを収録。用途と重み配置が異なり、ファイル同士は互換ではない。

## 実行条件

- ComfyUI手順はIdeogram 4.6対応のComfyUI v0.48.0以降、Hugging Face CLIでの認証、および公式モデルパックのライセンス同意を案内している。Diffusers手順はIdeogram 4.6 Devのライセンス同意、PyTorch、requirements-lock.txt記載の依存関係、テスト時の開発版Diffusersを必要とする。作者の記載ではBF16の評価環境はH200またはRTX PRO 6000 96 GB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIでは共有テキストエンコーダー、VAE、magic-prompt LoRAを取得し、BF16統合モデルを使うか、公式INT8変換モデルとComfyUI用LoRAを別々に配置する。対応するJSONワークフローを読み込み、ネイティブIdeogram4Scheduler設定を維持して4ステップから試す。DiffusersではIdeogram46PipelineにDiffusers用LoRAを読み込み、transformerへscale 1.0で適用・融合し、4ステップ、guidance_scale 1.0で生成する。これらはモデルカードに記載された手順で、ここで実機再現を確認したものではない。

## 変更履歴

- 2026-12-24: 初回登録
