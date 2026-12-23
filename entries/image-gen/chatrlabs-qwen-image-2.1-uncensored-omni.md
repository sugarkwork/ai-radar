---
name: "ChatR Labs Uncensored Omni — Quantized (Qwen-Image-2.1)"
genre: "image-gen"
url: "https://github.com/chatrlabs/Qwen-Image-2.1-Uncensored-Omni"
repo: "chatrlabs/Qwen-Image-2.1-Uncensored-Omni"
license: "unknown"
stars: 44
language: "Python"
created: "2026-10-29"
updated: "2026-12-04"
forks: 3
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 10
size_kb: 41
archived: false
flags: ["unverified"]
risk_notes: "「無審査」「成人プロンプトへの追従率」「低VRAMでの動作」などの投稿者による効果・性能主張は、このREADMEの記載からは確認できない。README記載の設定や動作が個別環境で再現するかは未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2122668075149557921"]
fetched_at: "2026-12-23T00:03:44.886337+00:00"
---

# ChatR Labs Uncensored Omni — Quantized (Qwen-Image-2.1)

## 出来ること

- Qwen-Image-2.1を基にしたrank-128アダプターを強度1.0でマージし量子化したモデル。READMEは、同一モデルでテキストからの画像生成と画像編集に対応すると説明している。GGUFはComfyUIで両方の用途に使える。

## 目的・背景

- 量子化済みChatR Labs Omniモデルのドキュメント、推論コード、チェックサムを提供するリポジトリ。重みはHugging Faceで配布され、量子化されているのはTransformer重みのみ。テキストエンコーダー、プロセッサー、VAEはベースリポジトリのものを使う。

## 依存関係

- ComfyUIでGGUFを使う手順では、Qwen-Image-2.1由来のテキストエンコーダーとVAEも必要。READMEはGGUFのDiffusers利用にも言及している。

## 実行条件

- ComfyUIの例はComfyUI 0.39.0、frontend 1.53.6でテストされたとREADMEに記載。互換ビルドではTextEncodeQwenImage21、QwenImage21Cache、INT8 ConvRotテキストエンコーダー対応が条件。推奨開始設定は35 steps、true CFG 5.0、ComfyUIのer_sde samplerとsimple scheduler。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hugging Faceの量子化配布からGGUF（例: Q4_K_MまたはQ5_K_M）を取得する。2. Qwen-Image-2.1のテキストエンコーダーとVAEを用意する。3. GGUFをComfyUI/models/diffusion_models、テキストエンコーダーをmodels/text_encoders、VAEをmodels/vaeに配置する。4. ComfyUIのUnet Loader (GGUF)でGGUFを選択し、35 steps、true CFG 5.0、er_sdeとsimpleを設定して生成または編集する。READMEでは負のプロンプトに単一スペースを指定することを推奨している。

## 変更履歴

- 2026-12-23: 初回登録
