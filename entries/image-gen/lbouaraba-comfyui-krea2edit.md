---
name: "ComfyUI-Krea2Edit"
genre: "image-gen"
url: "https://github.com/lbouaraba/comfyui-krea2edit"
repo: "lbouaraba/comfyui-krea2edit"
license: "Apache-2.0"
stars: 845
language: "Python"
created: "2026-07-07"
updated: "2026-10-16"
forks: 71
open_issues: 29
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 84
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122616677368017045"]
fetched_at: "2026-12-22T19:20:28.686172+00:00"
---

# ComfyUI-Krea2Edit

## 出来ること

- Krea 2向けのComfyUIノード群。READMEによると、入力画像を潜在表現とQwen3-VLテキストエンコーダの両方に渡して指示ベースの画像編集を行い、1枚または2枚の参照画像を扱える。Identity EditとGeneral EditのLoRAを用途に応じて使う。

## 目的・背景

- READMEは、このノード群がKrea 2 Identity Edit LoRAの学習時と同様の二重条件付けを行うと説明している。参照画像を画像特徴と指示文の意味的な根拠の両方に使う設計。性能や品質の説明はREADMEの記述であり、独立した実機検証結果ではない。

## 依存関係

- ComfyUIのネイティブKrea 2対応、Krea 2 RawまたはTurboモデル、Krea 2で使うQwen3-VL 4Bテキストエンコーダ、Krea 2 Identity Edit LoRAが必要。READMEでは追加のPython依存関係はないとしている。LoRA重みはノードとは別配布で、READMEは重み側にKrea 2 Community License Agreementが適用されると記載。

## 実行条件

- ComfyUIのcustom_nodesディレクトリにリポジトリをcloneし、ComfyUIを再起動する。基本利用では、画像をVAEEncodeとKrea2EditGroundedEncodeに接続し、モデルをKrea2EditModelPatchに接続してKSamplerへ配線する。READMEは、両ノードが必要と説明している。ピクセル経路を使う場合は出力解像度を知らせるtarget_latentの接続も推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI/custom_nodesで `git clone https://github.com/lbouaraba/comfyui-krea2edit` を実行してComfyUIを再起動する。2. Krea 2モデル、Qwen3-VL 4Bエンコーダ、用途に合うLoRAを用意する。3. LoadImageをVAEEncodeとKrea2EditGroundedEncode.imageへ接続し、編集指示をpromptへ入力する。4. Krea2EditModelPatchとKrea2EditGroundedEncodeをKSamplerへ接続し、出力latentを設定して実行する。二画像編集では2枚目を各ノードの`_b`入力へ接続する。

## 変更履歴

- 2026-12-22: 初回登録
