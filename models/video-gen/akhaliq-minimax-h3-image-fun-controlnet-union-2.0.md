---
name: "MiniMax-H3-Fun-ControlNet-Union-2.0（akhaliq配布）"
genre: "video-gen"
url: "https://huggingface.co/akhaliq/MiniMax-H3-Image-Fun-Controlnet-Union-2.0"
model: "akhaliq/MiniMax-H3-Image-Fun-Controlnet-Union-2.0"
license: "other"
flags: ["unverified"]
risk_notes: "MiniMax H3 Community License Agreementには適用地域の制限があり、米国・EU・英国・韓国は除外地域と記載。商用利用条件や利用制限を含むため、利用前にライセンス本文を確認すること。配布者が記載する再現・性能結果は独立に確認していない。"
downloads: 131
likes: 24
created: "2026-11-17"
updated: "2026-11-19"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/aiaicreate/status/2123207972188987811"]
fetched_at: "2026-12-24T09:54:41.458135+00:00"
---

# MiniMax-H3-Fun-ControlNet-Union-2.0（akhaliq配布）

## 出来ること

- 配布者のREADMEでは、MiniMax-H3動画モデルにCanny、Depth、HED、MLSD、Pose、Scribble、Layout、Grayの制御動画を入力するControlNet-Union-2.0として説明されている。動画インペイントにも対応すると記載。READMEはH3-Image DiTでは制御信号が出力を導かず、画像モデル用の適応学習が必要と報告している。

## 目的・背景

- MiniMax-H3動画モデルに複数種類の制御条件を適用するための制御ブランチ重みを配布。配布者は公式デモの再現や画像を反復フレーム化する利用法も紹介しているが、これらの検証結果は配布者による報告。

## 収録ファイル

- READMEによると、controlnet/にControlNetブランチ重みと設定、merge/に実行・再現用スクリプト、comfyui/workflows/に2.0用に調整したワークフロー、assets/にサンプルや検証画像を収録。ベースのMiniMax-H3重みは別途必要。

## 実行条件

- 公式ControlNet-Union-2.0カードはVideoX-Funを利用する手順を掲載し、ベースMiniMax-H3と制御重みの両方を配置するよう案内。公式カードは、トランスフォーマーとQwen3-VLテキストエンコーダーが各約62 GBで、80 GB GPUではオフロードが必要と説明する。配布者READMEはComfyUI 0.35以上の手順も記載するが、記載されたワークフローと重み構成の再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのVideoX-Fun手順では、ベースモデルとControlNet重みをmodels/Diffusion_Transformer以下に配置し、predict_v2v_control.py（インペイント時はpredict_v2v_control_inpaint.py）の設定でモデル名、minimax_h3_control_inpaint_post_norm.yaml、重みパス、制御動画、プロンプトを指定して実行する。公式カードはこの2.0重みに旧v1用設定を使うと重みの一部が読み込まれず誤った出力になると注意している。

## 変更履歴

- 2026-12-24: 初回登録
