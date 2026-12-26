---
name: "MiniMax-H3-PTD-LoRAs"
genre: "video-gen"
url: "https://huggingface.co/nynxz/MiniMax-H3-PTD-LoRAs"
model: "nynxz/MiniMax-H3-PTD-LoRAs"
license: "other"
downloads: 0
likes: 7
created: "2026-10-20"
updated: "2026-10-26"
flags: ["unverified"]
risk_notes: "MiniMax H3 Community License Agreementの適用地域には制限があり、配布ページではEU、英国、韓国、米国を除外している。利用前にライセンス本文と地域条件を確認すること。速度・品質に関する主張は配布者の記載で、独立検証ではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/superfang119/status/2124355084280852773"]
fetched_at: "2026-12-26T20:39:24Z"
---

# MiniMax-H3-PTD-LoRAs

## 出来ること

- MiniMax-H3向けPTD（Per-Timestep Distillation）アダプターをComfyUIで使うための配布物。配布ページにはEPFL由来の4・6ステップ版と、Ref2VA系の4・8ステップ版などが掲載され、BF16およびINT8形式を含む。配布者はINT8版のサイズ縮小やアダプター誤差を説明しているが、画質への影響は用途ごとに確認が必要。

## 目的・背景

- PTDのステップ別アダプターをComfyUIで読み込み、少ない推論ステップでMiniMax-H3の動画生成を行うためのモデルファイル。配布ページによると、EPFL由来のチェックポイントをComfyUI用safetensorsに変換・圧縮し、taobao-content-ai由来のRef2VAアダプターにはINT8版も用意している。

## 収録ファイル

- 配布ページのptdディレクトリには、4・6ステップのBF16/INT8アダプター、INT8 r5版、Ref2VA 4・8ステップINT8版、RefAsymOPD 6ステップINT8版が掲載されている。ファイルごとに必要なベースモデルが異なるため、READMEの対応表を確認する。

## 実行条件

- ComfyUIとMiniMax-H3のTransformer、テキストエンコーダー、VAEが必要。配布者の手順では公式PTD ComfyUIパックとNynxz/ComfyUI-PTD-Compactをcustom_nodesに配置し、アダプターをComfyUI/models/ptd/に置く。INT8、Ref2VA、剪定ベースモデルにはcompact loaderを使う。README記載の基準例は1344×768・124フレーム。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では、Load Diffusion Model → Load PTD MiniMax-H3 Adapters (compact) → Basic GuiderとPTD Sampler/PTD Sigmas → SamplerCustomAdvanced → Separate AV Latent → VAE Decode系ノード、の順に接続する。Ref2VAアダプターにはRef2VAベースモデルを使う。FL2VA用とRef2VA用のアダプターを混在させない。通常のKSamplerやスケジュールの切り詰めは避けるよう配布者が案内している。

## 変更履歴

- 2026-12-26: 初回登録
