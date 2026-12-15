---
name: "MiniMaxImage_hdr_diffusers_vae"
genre: "image-gen"
url: "https://huggingface.co/Felldude/MiniMaxImage_hdr_diffusers_vae"
model: "Felldude/MiniMaxImage_hdr_diffusers_vae"
license: "bigscience-openrail-m"
flags: ["unverified"]
risk_notes: "モデルカード掲載の比較結果（PSNR、SSIM、色差、勾配エネルギー等）と画質向上の説明は配布者の報告であり、評価条件や実用上の再現性は独立に確認されていない。掲載のDiffusers例がこのVAEをMiniMax-H3の再構成にどう組み込むかは明確でない。"
downloads: 970
likes: 24
created: "2026-11-10"
updated: "2026-11-10"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/wildmindai/status/2121373897991847985"]
fetched_at: "2026-12-15T07:04:15Z"
---

# MiniMaxImage_hdr_diffusers_vae

## 出来ること

- MiniMax-H3の画像再構成・強調向けHDR VAEとして配布されている。モデルカードは、ベースVAEとの比較で勾配エネルギーや高周波成分の保持が増えたと説明する一方、画素誤差や色差はベースVAEの方が小さいと報告している。これらは配布者掲載の評価結果であり、独立検証済みの効果ではない。

## 目的・背景

- モデルカードによると、標準VAEで弱まりやすい細部、局所コントラスト、色の変化、エッジなどを保つ方向を目指し、画素単位の忠実性より画像特性の変化を重視している。

## 収録ファイル

- モデルページにはconfig.jsonとdiffusion_pytorch_model.safetensors（2.34 GB）が掲載されている。

## 実行条件

- モデルカードはDiffusers、Transformers、Accelerateのインストール例と、CUDA向けのbfloat16・device_map="cuda"を使うコード例を掲載している。Appleデバイスではdevice_mapを"mps"に切り替える旨の記載もある。必要なGPUメモリや対応環境の詳細は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例：`pip install -U diffusers transformers accelerate`。Pythonで`from diffusers import DiffusionPipeline`を読み込み、`DiffusionPipeline.from_pretrained("Felldude/MiniMaxImage_hdr_diffusers_vae", dtype=torch.bfloat16, device_map="cuda")`でパイプラインを読み込む。続いてプロンプトを渡して画像を取得する例がある。これはカード記載の利用例であり、VAE単体を既存のMiniMax-H3再構成パイプラインへ差し替える具体的手順は記載されていない。

## 変更履歴

- 2026-12-15: 初回登録
