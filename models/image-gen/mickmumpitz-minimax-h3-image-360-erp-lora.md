---
name: "MiniMax H3 Image 360° Equirectangular Panorama LoRA"
genre: "image-gen"
url: "https://huggingface.co/mickmumpitz/MiniMax-H3-Image-360-ERP-LoRA"
model: "mickmumpitz/MiniMax-H3-Image-360-ERP-LoRA"
license: "other"
flags: ["unverified"]
risk_notes: "作者によれば入力写真部分も再描画され、細部が変わる場合がある。生成される周囲の風景は実在の場所の復元を保証しない。ライセンスはEU・英国・韓国・米国を対象地域から除外しており、別途許諾が必要。"
downloads: 270
likes: 14
created: "2026-12-18"
updated: "2026-12-18"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2134855628652712406"]
fetched_at: "2026-12-21T14:08:00+00:00"
---

# MiniMax H3 Image 360° Equirectangular Panorama LoRA

## 出来ること

- 作者の説明では、写真を緑色の余白がある2:1の正距円筒図法キャンバスに配置し、余白を補完して360°パノラマを生成するLoRA。水平線と左右の継ぎ目を整える用途。テキストのみから360°画像を生成するモードはない。

## 目的・背景

- 同じ場所を異なるカメラ方向から描くための素材作成を想定。作者は評価画像8枚で全ての余白が埋まったと報告している。独立した評価結果は確認していない。

## 収録ファイル

- minimax_h3_image_360_erp_outpaint_lora_v1.safetensors、README.md、LICENSE、NOTICE、imagesディレクトリ。

## 実行条件

- モデルカード指定はComfyUI 0.45.0以上。MiniMax H3 Imageの拡散モデル、Qwen3VLテキストエンコーダー、VAEが必要。LoRAはmodels/loras/に配置する。必要VRAMの具体的な値はカードに記載なし。利用・再配布にはLICENSEとAcceptable Use Policyが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 1. 写真を1408×704の正距円筒図法キャンバス中央に投影する。作者の16:9写真の例では水平画角75°、yaw 0、pitch 0。残りを#00ff00で塗る。
2. MiniMaxH3ImageConditioningのimage_1にキャンバスを指定。NegativeはConditioningZeroOut、CFGは1。
3. 6ステップ、euler_ancestral、simpleを使用。BasicSchedulerからSplitSigmasでステップ3を境に分割し、最初の3ステップはLoRA強度1.0、後半3ステップは同じlatentをベースモデルで継続する。
4. 作者指定の補完指示に、場所全体を説明する短い一文を加える。緑が残る場合はseedを変更する。

## 変更履歴

- 2026-12-22: 初回登録
