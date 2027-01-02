---
name: "Steppe-H3-Video"
genre: "video-gen"
url: "https://huggingface.co/TensorForger/Steppe-H3-Video"
model: "TensorForger/Steppe-H3-Video"
license: "other"
downloads: 43937
likes: 24
created: "2026-12-08"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "投稿の「384×544・124フレーム→768×1088・243フレーム、通常3.3秒／4.9GiB、省VRAM 4.6秒／1.1GiB」という測定値は、確認したモデルカード本文では裏付けられなかった。カード掲載の138 msは22フレーム・256×256から39フレーム・512×512への処理で、VAEデコード前の値。投稿の測定値としては未確認。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2130251953917800601"]
fetched_at: "2027-01-02T04:31:22Z"
---

# Steppe-H3-Video

## 出来ること

- MiniMax-H3動画VAEの潜在表現を処理し、動画の幅・高さを2倍に拡大できる。時間方向の補間でフレームレートを2倍にする設定もあり、空間拡大と併用できる。2回目の空間パスを追加すると解像度を4倍にできる。生成される細部は入力と異なる場合がある。

## 目的・背景

- 動画をVAE潜在空間で拡大し、ベース動画モデルの再サンプリングなしで解像度やフレームレートを上げることを目的とする。モデルカードは、MiniMax-H3動画VAE専用のlatent upscalerとして説明している。

## 収録ファイル

- 259Mの蒸留版 `steppe_h3_video_259M_4step.safetensors`（既定4ステップ、1〜4ステップ）と、ベース版 `steppe_h3_video_259M_base.safetensors`（既定30ステップ）が配布されている。

## 実行条件

- ComfyUI-Steppe 1.4.0以降が必要。重みを `ComfyUI/models/latent_upscale_models/` に置き、MiniMax-H3動画VAEの潜在表現を使う。H3画像VAE、WanやFLUX.2など異なる潜在空間には対応しない。VAEデコード時間・メモリは個別に考慮する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUI-Managerから「Steppe」を導入するか `comfy node install steppe` を実行する。`H3 sampler → Separate AV Latent (video) → Steppe Upscale Latent → VAE Decode (H3 video VAE)` の順に接続する。空間拡大を有効にすると縦横2倍、時間拡大を有効にすると再生フレームレート2倍となるため、Create Videoのfpsも入力の2倍に設定する。音声はupscalerを通さず接続する。

## 変更履歴

- 2027-01-02: 初回登録
