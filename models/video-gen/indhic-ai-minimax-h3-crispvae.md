---
name: "MiniMax-H3 CrispVAE"
genre: "video-gen"
url: "https://huggingface.co/indhic-ai/MiniMax-H3-CrispVAE"
model: "indhic-ai/MiniMax-H3-CrispVAE"
license: "other"
downloads: 243
likes: 10
created: "2026-12-22"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "重みはMiniMax H3 Community License Agreementの対象で、EU、英国、韓国、米国など利用対象外の地域が記載されている。利用・再配布前に規約を確認すること。速度・画質の値は配布者の評価であり、独立実測ではない。作者が記載した実行環境はRTX 5090・PyTorch 2.13で、他GPUは未テスト。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135665974905024940"]
fetched_at: "2026-12-23T20:17:30+00:00"
---

# MiniMax-H3 CrispVAE

## 出来ること

- MiniMax-H3の正規化動画latentをフレームへデコードするVAEデコーダー。モデルカードでは、NVIDIA Sol-H3-VAEを基盤に、動画全体の静的内容をまとめるContentAnchor2Dと、細部を補うDetailHeadを加え、36層H3 VAEを教師として学習したと説明している。エンコードと音声VAEは対象外。鮮明さや速度の評価値は配布者による報告で、独立検証ではない。

## 目的・背景

- 配布者の説明によれば、動画デコードを高速化しつつ、生成latentの細部や質感を補うことを目的とする。配布者は「Crisper than stock is not closer to stock」と注意し、純正VAEの描写への忠実さを求める用途では純正VAEを使うよう案内している。

## 収録ファイル

- モデルカードにINT8版 `minimax_h3_crispvae_int8_convrot.safetensors`（約1.56 GiB）とBF16版 `minimax_h3_crispvae_bf16.safetensors`（約3.05 GiB）、ComfyUI-H3-CrispVAEノード、エクスポート用スクリプトを記載。コードはGPL-3.0、重みはMiniMax H3 Community License Agreementの対象とされる。配布者の説明ではINT8版はロード時にBF16へ展開される。

## 実行条件

- 作者のComfyUIノードREADMEはPyTorchと `safetensors` のみを追加依存として挙げ、Triton、FlashAttention-4、QuACKは不要と説明。RTX 5090・PyTorch 2.13で測定し、他GPUは未テストとしている。重みの利用地域・商用条件はMiniMax H3 Community License Agreementを確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIでは作者のREADMEに従い、ノードリポジトリを `ComfyUI/custom_nodes` に導入し、INT8またはBF16の重みを `ComfyUI/models/vae/` に配置してComfyUIを再起動する。`Load MiniMax-H3 CrispVAE` を追加し、その `VAE` 出力を標準のVAE Decodeまたは専用のMiniMax-H3 CrispVAE Decodeへ接続する。エンコードと音声には標準H3 VAEを残す。配布者はRTX 5090・1280×736・ComfyUI/PyTorch BF16で、デコードのみの所要時間を5秒動画で3.55秒・VRAM約5.7 GiB、15秒動画で10.39秒・約6.9 GiBと報告している。これらは配布者の測定値で、実用性・再現性は独立確認されていない。

## 変更履歴

- 2026-12-23: 初回登録
