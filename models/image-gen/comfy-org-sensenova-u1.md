---
name: "SenseNova U1（ComfyUI向け配布版）"
genre: "image-gen"
url: "https://huggingface.co/Comfy-Org/SenseNova-U1"
flags: ["unverified"]
risk_notes: "投稿の「家1軒につき1プロンプト」や街全体の季節・素材変換は投稿者の制作報告。配布元READMEは同じ結果の再現を保証していない。"
model: "Comfy-Org/SenseNova-U1"
downloads: 361112
likes: 68
created: "2026-11-18"
updated: "2026-12-15"
license: "apache-2.0"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/flxrnc/status/2134563045456093464"]
fetched_at: "2026-12-21T07:03:00Z"
---

# SenseNova U1（ComfyUI向け配布版）

## 出来ること

- 配布元はSenseNova U1.6を使うテキストからの画像生成と、参照画像への編集指示による画像編集のComfyUIワークフローを案内している。

## 目的・背景

- ComfyUI向けに再パッケージされたモデル配布。投稿者は冬の街を制作し、編集でネオン、羊毛風、春の表現に変えたと述べている。

## 収録ファイル

- README記載のチェックポイントは sensenova_u1.6_8b_mot_bf16.safetensors と sensenova_u1.6_8b_mot_int8_convrot.safetensors。8ステップ用LoRAは sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors。配布ツリーには text_encoders もある。

## 実行条件

- ComfyUI向け。チェックポイントは models/checkpoints、LoRAは models/loras に配置する。配布元READMEにはOS・最低VRAM・ComfyUIの最低バージョンの指定がない。ライセンス表記は Apache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの配置例に従ってモデルを配置し、リンク先の image_sensenova_u16_t2i.json または image_sensenova_u16_image_edit.json をComfyUIで開く。生成では文章を入力し、編集では参照画像と編集指示を指定する。

## 変更履歴

- 2026-12-22: 初回登録
