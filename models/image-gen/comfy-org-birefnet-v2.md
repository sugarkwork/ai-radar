---
name: "BiRefNet v2 for ComfyUI"
genre: "image-gen"
url: "https://huggingface.co/Comfy-Org/BiRefNet-v2"
model: "Comfy-Org/BiRefNet-v2"
license: "other"
downloads: 70821
likes: 39
created: "2026-12-05"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "モデルページのライセンス表示はdinov3-license。元モデルの公式カードはMITに加えてDINOv3 Licenseの遵守を案内し、商用利用条件への参照もあるため、利用前に対象ウェイトの条件を確認してください。ワークフローのlite版速度・精度の説明は作者側の記述で、独立した実測結果ではありません。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SlipperyGem/status/2130903322878263366"]
fetched_at: "2026-12-28T04:49:10+00:00"
---

# BiRefNet v2 for ComfyUI

## 出来ること

- ComfyUI上で画像の背景除去やマスク生成に使うモデル。公式カードはDIS5K版を細い構造を保つ一般的な切り抜き、lite版を同用途でより小さく速い選択肢、COD版を背景に紛れる対象、HRSOD版を高解像度写真の主対象切り抜き向けと説明している。

## 目的・背景

- Comfy-OrgによるBiRefNet v2のComfyUI向け再パッケージ。元のモデルリポジトリはZhengPeng7/BiRefNet-V2系列として公式カードに案内されている。投稿の「以前の2倍よい」という性能比較は公式資料で確認できない。

## 収録ファイル

- 公式カードに記載のsafetensors: `birefnet_v2_dis5k_bf16.safetensors`、`birefnet_v2_lite_dis5k_bf16.safetensors`、`birefnet_v2_cod_bf16.safetensors`、`birefnet_v2_hrsod_bf16.safetensors`。

## 実行条件

- ComfyUI用。モデルファイルを `ComfyUI/models/background_removal/` に置く手順が公式カードにある。必要なComfyUIの版やハードウェア要件は確認した公式モデルカードに明記されていない。公式ワークフローの案内ではComfyUIを更新し、必要なモデルを用意するよう述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ワークフローを読み込み、`Load Image` のサンプル画像を置き換える。`bg_removal_name` でチェックポイントを選択し、`expand` でマスク境界を調整する。正の値で拡張、負の値で縮小、0でモデル出力のマットを維持するという説明はワークフロー作者の記載。

## 変更履歴

- 2026-12-28: 初回登録
