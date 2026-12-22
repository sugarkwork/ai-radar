---
name: "Krea 2 Identity Edit V2"
genre: "image-gen"
url: "https://huggingface.co/conradlocke/krea2-identity-edit"
model: "conradlocke/krea2-identity-edit"
license: "other"
downloads: 283329
likes: 1001
created: "2026-07-07"
updated: "2026-10-16"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122616677368017045"]
fetched_at: "2026-12-22T19:21:11+00:00"
---

# Krea 2 Identity Edit V2

## 出来ること

- 作者は、人物写真を別の場面・ポーズ・服装・照明へ再配置する用途を説明している。人物の合成やキャラクターシート作成にも対応するとしている。これは作者の説明であり、独立した性能評価ではない。

## 目的・背景

- Krea 2 Raw向けの非公式コミュニティ fine-tune。作者は人物の同一性を保った再配置を目的とし、Identity Edit V2を汎用編集モデルではないと説明している。削除・色変更・カメラ変更にはGeneral Edit V2を案内している。

## 収録ファイル

- モデルリポジトリにはIdentity Edit V2およびGeneral Edit V2のLoRA、低VRAM向けr128/r64版、旧版、ライセンス関連ファイルなどが掲載されている。対象モデルファイルは `krea2_identity_edit_v2.safetensors`。

## 実行条件

- 作者の説明ではComfyUI-Krea2EditのV2ノード（2.0.0以上）が必要。LoRAはin-context VAE tokensとimage-grounded Qwen3-VL encodingを使い、標準ノードでは必要なconditioningを提供しないとしている。生成解像度は2MP以下を推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者推奨の人物1人の再配置設定はTurbo、8 steps、CFG 1.0、ref_boost 2、grounding_px 768、placement `beside` または `aligned`。人物を既存シーンへ追加する例では、シーン画像をimage 1、人物をimage 2とし、sceneを`aligned`、personを`beside`、ref_boostを人物2–3・scene 1とする。服装、人物の見える範囲、光が当たる位置を具体的にプロンプトへ書くよう作者は勧めている。掲載手順であり、実機再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
