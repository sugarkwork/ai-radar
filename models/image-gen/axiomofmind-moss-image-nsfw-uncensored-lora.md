---
name: "Moss Image NSFW Uncensored LoRA"
genre: "image-gen"
url: "https://huggingface.co/axiomofmind/Moss-image-nsfw-uncensored-lora"
model: "axiomofmind/Moss-image-nsfw-uncensored-lora"
license: "apache-2.0"
downloads: 72719
likes: 1256
created: "2026-10-18"
updated: "2026-10-25"
flags: ["unverified"]
risk_notes: "投稿の「71MB」は公式カードのComfyUI用ファイル表記70.93 MiBと概ね一致する。一方、ComfyUIではLoRAの種類に合った専用ファイルとネイティブMOSS-Image対応のバージョン（カード記載ではコミットb1a247c以降）が必要で、汎用のルートファイルを直接使うとLoRAキーが読み込まれない場合がある。投稿の「ログイン不要」は今回確認した資料からは判定できない。手順・機能は配布者の説明に基づき、実用性と再現性は未確認。"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/0xSWYAM/status/2132909958035595693"]
fetched_at: "2026-12-17T08:19:27.460106+00:00"
---

# Moss Image NSFW Uncensored LoRA

## 出来ること

- 配布者は、このLoRAをMOSS-Image-SFTまたはMOSS-Image-Baseに適用し、成人を対象とした写真風の画像生成に使うものと説明している。MOSS-Image-SFTを推奨ベースモデルとしている。機能・用途の説明は配布者によるもので、独立した生成検証は未実施。

## 目的・背景

- 配布者の説明では、成人の架空人物を含む合法な創作向け。未成年や年齢不詳の人物、非合意の性的表現、実在する特定人物の性的表現などへの使用を禁じている。生成画像には解剖学的な誤りやプロンプトとの不一致が生じ得るとも記載されている。

## 収録ファイル

- 公式カードには、Diffusers/PEFT形式のLoRAとComfyUIネイティブ形式のLoRAが掲載されている。ComfyUI用ファイルは70.93 MiB、504 tensorsと記載。投稿の「71MB」はこのサイズと概ね一致する。

## 実行条件

- Diffusersの例ではdiffusers、transformers、accelerateを導入し、OpenMOSS-Team/MOSS-Image-SFTを読み込んでLoRAを適用する。ComfyUIではネイティブMOSS-Image対応が必要で、公式カードは対応コミットをb1a247c以降としている。必要なハードウェア条件は確認できた資料に明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Diffusers例ではベースモデルをDiffusionPipeline.from_pretrainedで読み込み、load_lora_weights("axiomofmind/Moss-image-nsfw-uncensored-lora")で適用する。トリガーワードはmoss_xvstyle。ComfyUIでは専用のComfyUI版LoRAを使い、配布者推奨の強度は0.8（0.7または0.9も提示）。汎用のルートLoRAはComfyUIで読み込めない場合があるため、公式カード記載の専用ファイルと対応バージョンを確認する。

## 変更履歴

- 2026-12-17: 初回登録
