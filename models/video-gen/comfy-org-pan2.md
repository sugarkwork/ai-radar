---
name: "PAN 2 (Comfy-Org)"
genre: "video-gen"
url: "https://huggingface.co/Comfy-Org/PAN2"
model: "Comfy-Org/PAN2"
license: "apache-2.0"
downloads: 246028
likes: 60
created: "2026-11-15"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "Comfy-OrgのREADMEは配置先を示すが、ComfyUIの必要バージョン、ハードウェア要件、実行手順の詳細は記載していない。ComfyUI上での再現性と実用性は未確認。IFMはPAN 2のシミュレーションについて、長い計画の失敗、プロンプト感度、物理制約違反の可能性を記載している。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wildmindai/status/2122355272437883117"]
fetched_at: "2026-12-22T04:13:50Z"
---

# PAN 2 (Comfy-Org)

## 出来ること

- X投稿者は、PAN 2をComfyUIで利用できるようになったと述べ、画像とテキストによる観測（画像は任意）とテキストで記述した行動から、行動後の状態を動画としてシミュレーションすること、概念推論にLLM、知覚推論に29B MMDiTを使うことを紹介している。IFMのモデルカードも、任意の開始画像とテキスト記述の行動を入力して最長20秒の動画を生成するモデルと説明する。これはモデル提供者の説明であり、現実の結果を予測・保証するものではない。

## 目的・背景

- IFMは、PAN 2をエージェントやロボットの行動候補を事前にシミュレーションするための汎用ワールドモデルとして説明している。提供者が記載する制約として、長い計画では約3分の2のシミュレーションに未実行のステップが少なくとも1つ含まれること、プロンプトの言い回しに敏感なこと、複数クリップ間で見た目がずれること、細かな器用動作を粗くしか指定できないこと、途中状態で物理制約に反する場合があることが挙げられている。シミュレーションは実際に起きたことや今後起きることの証拠として扱わないようIFMは明記している。

## 収録ファイル

- Comfy-OrgのREADMEは、`models/diffusion_models/` に `fastpan2_int8_convrot.safetensors`、`pan2_bf16.safetensors`、`pan2_int8_convrot.safetensors`、`models/text_encoders/` に `qwen3.5_9b_bf16.safetensors` と `qwen3.5_9b_int8_convrot.safetensors`、`models/vae/` に `wan2.2_vae.safetensors` を配置する構成を掲載している。

## 実行条件

- Comfy-OrgのREADMEで確認できるのはファイルの配置先までで、必要なComfyUIの版、GPU・VRAM要件、依存関係、ファイルごとの選択条件は記載されていない。IFMの別リポジトリには独自のローカル実行環境と設定が載っているが、Comfy-Org版の条件としては流用していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIのルートにある `models/` 以下へ、READMEに示されたモデルを `diffusion_models/`、テキストエンコーダーを `text_encoders/`、VAEを `vae/` に置く。READMEにはワークフローへのリンクがあるが、ページ上で確認できた説明にはComfyUI上の実行操作や設定値の詳細はない。

## 変更履歴

- 2026-12-22: 初回登録
