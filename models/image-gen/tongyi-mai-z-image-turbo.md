---
name: "Tongyi-MAI / Z-Image-Turbo"
genre: "image-gen"
url: "https://huggingface.co/Tongyi-MAI/Z-Image-Turbo"
model: "Tongyi-MAI/Z-Image-Turbo"
license: "apache-2.0"
downloads: 855528
likes: 5443
created: "2025-11-25"
updated: "2026-01-30"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/wquguru/status/2122910450111443289"]
fetched_at: "2026-12-24T00:00:00+09:00"
---

# Tongyi-MAI / Z-Image-Turbo

## 出来ること

- Tongyi-MAIの6Bパラメータ画像生成モデル。公式READMEでは、Z-Image-Turboは蒸留版で、8 NFEsでの生成、英語・中国語テキスト描画、16GB VRAMの消費者向けデバイスへの適合を説明している。これらは配布元の説明であり、独立した性能測定ではない。

## 目的・背景

- Z-Imageモデルファミリーの高速な画像生成向けバリアント。公式READMEはTurboを8ステップの蒸留モデルとして位置づけている。

## 収録ファイル

- Hugging Face上のTongyi-MAI/Z-Image-Turbo配布物。モデルカードでSafetensors形式と6Bパラメータが確認できる。

## 実行条件

- 公式モデルカードはDiffusers、Transformers、Accelerateを使う例を掲載。公式READMEの例はPyTorch、Diffusers、bfloat16、CUDAを使用し、VRAMが限られる場合のCPU offloadも記載している。依存バージョンなどの詳細は公式READMEを参照。

対応言語: 画像生成時の英語・中国語テキスト描画を作者が説明。ほかの入力言語での対応範囲は確認できない。（出典: https://github.com/Tongyi-MAI/Z-Image/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では `pip install -U diffusers transformers accelerate` を実行し、`DiffusionPipeline.from_pretrained("Tongyi-MAI/Z-Image-Turbo", dtype=torch.bfloat16, device_map="cuda")` でロードして、`pipe(prompt).images[0]` で生成する。公式READMEのDiffusers例では `ZImagePipeline` を使い、CUDAへ移動、Turbo向け `guidance_scale=0.0` と `num_inference_steps=9`（DiT forwardは8回）を指定して画像を保存する。VRAMが限られる場合の設定として `pipe.enable_model_cpu_offload()` も示されている。

## 変更履歴

- 2026-12-23: 初回登録
