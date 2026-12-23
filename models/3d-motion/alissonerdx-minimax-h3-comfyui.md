---
name: "MiniMax H3 LoRAs for ComfyUI — Face Motion v1.0"
genre: "3d-motion"
url: "https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI"
model: "Alissonerdx/Minimax-H3-ComfyUI"
license: "other"
flags: ["unverified"]
risk_notes: "配布者は実験的な研究モデルと説明しており、結果は入力クリップ等で大きく変わるとしている。実用性・再現性は未確認。実写の人間の顔向けで、アニメ・様式化キャラクターではうまく動かない可能性がある。"
downloads: 306220
likes: 761
created: "2026-09-06"
updated: "2026-12-23"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/sep_is_heim/status/2135610854875812152"]
fetched_at: "2026-12-23T15:18:49Z"
---

# MiniMax H3 LoRAs for ComfyUI — Face Motion v1.0

## 出来ること

- Face Motion v1.0は、参照画像の人物に、動画由来の表情、発話時の口の動き、まばたき、視線、頭部の動きを反映するLoRAとして掲載されている。入力動画をそのままH3へ渡すのではなく、ComfyUI-MFMで頭部メッシュ動画に変換してガイドにする。配布者は実写の人間の顔向けと説明し、アニメや様式化キャラクターではうまく動かない可能性を挙げている。

## 目的・背景

- モデルカードでは、MiniMax H3向けの実験的LoRA群であり、主にref2va重みでテストした研究モデルとされる。結果は元クリップ、解像度、プロンプト、参照画像に大きく左右されると配布者は説明している。

## 収録ファイル

- Face Motion v1.0には384p版と512p版があり、それぞれ`fro98`圧縮版と`full`版が掲載されている。384pは人物ごとに異なるパステル色のメッシュ、512pは全員同じスタジオブルーのメッシュを想定する。配布者の記載では`full`は各310 MB、`fro98`は384pが44 MB、512pが28 MB。

## 実行条件

- ComfyUI、MiniMax H3のref2va重み、およびComfyUI-MFM 0.9.0以降が前提として記載されている。メッシュ生成にはGNM workerが必要で、GNMとSAM 3.1のモデルは初回利用時に取得されるとガイドにある。384pではMFMの`per_person`、512pでは`gnm_studio`を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ガイドの手順では、ComfyUI-MFMとGNM workerを導入してComfyUIを再起動し、MFM Mesh Pickerで追跡する人物を選択する。使用するLoRAに合わせて`color_mode`を設定し、まばたき・遮蔽・位置変化の際のメッシュ重畳と口の動きを確認する。`mesh_only`で黒背景上に描画したメッシュを元動画のフレームレートでガイドとして使う。LoRAは通常のLoRAとして読み込み、強度1.0を開始点に調整する。プロンプトは`face_motion:`から始まる6行形式で、トリガー、人物定義、詳細説明、音景、非劇中音楽を記述する。

## 変更履歴

- 2026-12-23: 初回登録
