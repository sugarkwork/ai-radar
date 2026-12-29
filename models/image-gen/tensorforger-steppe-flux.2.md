---
name: "Steppe-Flux.2"
genre: "image-gen"
url: "https://huggingface.co/TensorForger/Steppe-Flux.2"
license: "mit"
model: "TensorForger/Steppe-Flux.2"
downloads: 17233
likes: 30
created: "2026-11-24"
updated: "2026-11-25"
flags: []
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2125757029306487252"]
fetched_at: "2026-12-30T00:00:00+09:00"
---

# Steppe-Flux.2

## 出来ること

- FLUX.2 VAEの画像潜在表現を縦横2倍に拡大する生成アップスケーラー。2回連続で適用して4倍にでき、hff設定で細部やシャープネスを調整できる。対象は画像のみで、動画やフレームレートの拡大には対応しない。小さい文字や背景の顔は改善が限定的と作者は説明している。

## 目的・背景

- 画像生成後の潜在表現を拡大し、ベースモデルの追加サンプリングやプロンプトなしでVAEからデコードする。作者のRTX 5090でのベンチマークでは、512→1024、バッチ1、VAEデコード込みの処理時間とピークVRAMは、200M 1-stepが172ms・3.0GB、20M 1-stepが131ms・2.6GB。1,000枚の写真を使った作者の測定であり、独立実測ではない。

## 収録ファイル

- bfloat16形式のsafetensorsとして、200M 1-step、200M base、20M 1-stepを収録。200Mと呼ばれるモデルのパラメータ数は公式カードでは192M。FLUX.2 VAEや画像生成モデルの重みは含まれない。モデルのライセンスはMIT。

## 実行条件

- ComfyUIでの利用にはComfyUI-Steppe 1.1.0以降と、対応するFLUX.2 VAEが必要。FLUX.2 [dev]、[klein]、MOSS-Imageの対応潜在表現を対象とする。FLUX.1、Wan、Qwen-Imageなどの異なるVAEには本モデルは対応しない。必要VRAMはモデル、解像度、デコーダーなどに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUI-Managerで「Steppe」を検索してインストールし、ComfyUIを再起動する。Load Steppe Upscalerでsteppe_flux_2_*を選び、KSampler → Steppe Upscale Latent → VAE Decodeの順に接続する。重みは初回利用時に自動取得される。手動配置する場合はComfyUI/models/latent_upscale_modelsに置く。

## 変更履歴

- 2026-12-29: 初回登録
