---
name: "Qwen-Image-2.1 360° Panorama Outpaint LoRA v0.1"
genre: "image-gen"
url: "https://huggingface.co/nomadoor/qwen-image-2.1-360-panorama-outpaint-lora"
model: "nomadoor/qwen-image-2.1-360-panorama-outpaint-lora"
license: "other"
flags: ["unverified"]
risk_notes: "LoRAは単一の学習実行による中間チェックポイントで、配布者は一部の場面で継ぎ目が崩れること、人物の歪み、通常のスナップ写真では配置が難しいこと、写実以外のスタイルは未テストと記載。投稿者の別LoRAとの比較評価も独立検証ではない。"
downloads: 1995
likes: 8
created: "2026-10-30"
updated: "2026-10-30"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/SlipperyGem/status/2134857181908611263"]
fetched_at: "2026-12-21T23:11:46Z"
---

# Qwen-Image-2.1 360° Panorama Outpaint LoRA v0.1

## 出来ること

- 配布者の説明では、Qwen-Image-2.1用の画像編集LoRA。2:1の正距円筒図法（ERP）キャンバスに配置した写真をもとに、緑色の領域を補完して360°パノラマを作り、左右の端がつながる出力を目指す。配布者のテストでは、ベースモデル単体でも緑色領域は補完でき、このLoRAの主な効果は左右の継ぎ目をより自然につなぐこととされている。これは配布者の説明であり、独立実測ではない。

## 目的・背景

- 配布者は、写真をERPキャンバスに置いて残りを緑色に塗り、写真同士が自然につながる360°パノラマを生成する用途として公開している。学習データは公開パノラマ等から作成した入力・目標ペアと説明されている。

## 収録ファイル

- モデルカード記載のLoRAファイル: `qwen_image_2_1_360_panorama_outpaint_lora_v0_1.safetensors`。ベースモデルはQwen/Qwen-Image-2.1。ライセンス欄は`qwen-research`で、カードにはQwen Research License Agreementに従う派生物と記載。

## 実行条件

- ベースモデルQwen-Image-2.1とLoRAを使用する。ComfyUI手順ではComfyUI-Panorama-StickersのPanorama Studioノードが入力画像作成に使われる。ノードREADMEはComfyUI 0.35.0以降を要件とし、Panorama Circular VAE利用時はComfyUI 0.44.0以降と記載。LoRAカードはテスト時設定として強度0.8、25 steps、CFG 1、出力2048×1024を示す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 1. ComfyUIのPanorama Studioで2:1 ERPキャンバスを作り、写真を配置して背景を純緑（`#00FF00`）にする。出力画像を入力にする。2. プロンプトを`Fill the green areas to complete a seamless 360° equirectangular panorama.`で始め、必要なら緑色領域に描く内容を続ける。3. LoRA強度0.8、25 steps、CFG 1、2048×1024は配布者がテストに使った設定例。設定や出力の再現性は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
