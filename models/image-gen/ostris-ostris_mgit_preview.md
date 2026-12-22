---
name: "Ostris MGIT (preview)"
genre: "image-gen"
url: "https://huggingface.co/ostris/ostris_mgit_preview"
model: "ostris/ostris_mgit_preview"
license: "apache-2.0"
downloads: 1822
likes: 24
created: "2026-12-15"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "作者はこのモデルを学習継続中のプレビューと説明し、品質・プロンプト追従・文字描画は未完成で失敗例があると記載しています。RTX 5090での速度とVRAM使用量は作者記載の値で、独立した実測は確認していません。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134229014332010975"]
fetched_at: "2026-12-21T23:49:43+00:00"
---

# Ostris MGIT (preview)

## 出来ること

- テキストから画像を生成する、拡散モデルではない masked generative image transformer（MGIT）のプレビュー版です。モデルカードでは1024×1024画像を既定30ステップで生成すると説明しています。

## 目的・背景

- 作者は、学習を続けている段階でアーキテクチャとサンプラーを試せるよう公開したと説明しています。モデルカードにはMGITのコード表現、サンプリング方式、拡散モデルとの比較が記載されています。

## 収録ファイル

- モデルカードによると、チェックポイント `ostris_mgit_preview.safetensors` はbf16の一体型ファイルで、transformer・画像tokenizer・vision towerを含みます。リポジトリには `modeling_ostris_mgit.py`、`config.json`、prompt tokenizerを含む `tokenizer/` も記載されています。

## 実行条件

- 作者のDiffusers例は `diffusers`、`transformers`、`torch` を使用し、bf16とCUDAを指定しています。作者が記載する検証環境は diffusers 0.39.0.dev0、transformers 5.5.3、torch 2.13 で、画像の高さと幅は32の倍数です。作者による速度・VRAMの目安はRTX 5090、bf16で1024×1024・30ステップ時に約9秒・約18 GBです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのDiffusers例では `AutoModel.from_pretrained("ostris/ostris_mgit_preview", trust_remote_code=True, torch_dtype=torch.bfloat16, device_map="cuda")` で読み込み、`model.generate(prompt, height=1024, width=1024, num_inference_steps=30, guidance_scale=3.5, seed=42)` で生成し、返された画像を保存します。カードにはComfyUI向けにComfyUI-Ostris-MGITを導入し、チェックポイントを `ComfyUI/models/checkpoints` に置く手順も記載されています。

## 変更履歴

- 2026-12-22: 初回登録
