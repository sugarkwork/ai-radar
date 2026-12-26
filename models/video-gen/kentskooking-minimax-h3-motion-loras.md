---
name: "MiniMax H3 Motion LoRAs"
genre: "video-gen"
url: "https://huggingface.co/kentskooking/MiniMax-H3-Motion-LoRAs"
model: "kentskooking/MiniMax-H3-Motion-LoRAs"
license: "mit"
flags: ["unverified"]
risk_notes: "モーション特性や画質保持の効果は配布者の説明で、独立した実機検証は未確認。LoRAとワークフローはMITと記載されているが、MiniMax H3ベースチェックポイントには上流のCommunity License Agreementが適用される。"
downloads: 5874
likes: 38
created: "2026-12-19"
updated: "2026-12-25"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/sep_is_heim/status/2136334738965299641"]
fetched_at: "2026-12-25T23:53:01Z"
---

# MiniMax H3 Motion LoRAs

## 出来ること

- 配布者の説明では、MiniMax H3向けにアニメーション動作を付与するattention-only motion LoRAを収録。Anim2D Motion V1は2Dアニメ風の動き向けで、ComfyUI用ワークフローも含まれる。効果の独立検証は未確認。

## 目的・背景

- 配布者は、MiniMax H3の自然な質感・照明・ディテールを保ちながら、異なるアニメーション動作の傾向を加える目的として説明している。

## 収録ファイル

- Anim2D Motion V1の重み `H3_Anim2D_Motion_V1_768.safetensors`（94.6 MB）と `H3_Anim2D_Lora_Basic_Workflow.json` を確認。モデルカードにはStopMot Motion V1、AnimateDiff V2なども記載されている。

## 実行条件

- モデルカードの推奨はComfyUI-MiniMaxH3-Experiments v0.4.0以降。Anim2D Motion V1は `H3ExperimentsBypassLoRA`、強度1.0、start_sigma 1.0、end_sigma 0.75〜0.82などの設定例がある。MiniMax H3ベースモデルが必要で、ベースモデル利用には上流ライセンス条件が適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Anim2Dのトリガーはプロンプト先頭に `Anim2D, `（末尾のカンマと空白を含む）を付ける。配布ページにはComfyUIで使う推奨設定とワークフローの説明がある。記載された設定・効果は配布者の案内で、こちらでは実機動作を確認していない。

## 変更履歴

- 2026-12-26: 初回登録
