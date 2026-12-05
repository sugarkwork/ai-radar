---
name: "MossRef (Anime-TextRef v1)"
genre: "image-gen"
url: "https://github.com/Neon3579/MossRef"
repo: "Neon3579/MossRef"
license: "Apache-2.0"
stars: 4
language: "Python"
created: "2026-11-23"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 1423
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成例・評価値・効果は独立に検証されていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/toyxyz3/status/2124939486253682724"]
fetched_at: "2026-11-24T02:34:08.290870+00:00"
---

# MossRef (Anime-TextRef v1)

> 出典の確認日時: 2026-11-24 02:33 UTC ～ 2026-11-24 02:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ComfyUI上でMOSS-Image-SFTを使う際、1〜3枚の参照画像からキャラクター、衣装、画風などをプロンプトまたはrole指定で参照する画像生成アダプター／ノードです。複数参照を組み合わせる例や、参照対象を限定するプロンプト例がREADMEにあります。

## 目的・背景

- READMEでは、参照画像の属性を取り込みつつ、ベースモデルのtarget FFN重みを変更せず、ベースの線画や色を保つ設計と説明しています。これは配布者の説明であり、独立した効果検証ではありません。

## 依存関係

- README記載では追加のPythonパッケージは不要です。ComfyUIのMOSS-Image-SFTローダー、MOSS-Image-SFTのUNET、Qwen3.5-9B CLIP、VAEが必要です。別途Moss-Image-Editのadapter_config.jsonとadapter_model.safetensorsを取得し、Anime-TextRef v1の重みを所定のフォルダーに配置します。

## 実行条件

- READMEはBF16、FP8、INT8-convrotのComfyUI MOSS-Image-SFTローダーに対応すると記載しています。導入後にComfyUIを再起動し、付属ワークフローを読み込みます。複数参照ではTextEncodeMOSSImageEditとMossRefApplyで画像の順番を一致させる必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをComfyUI/custom_nodesへcloneし、Anime-TextRefの重みをComfyUI/models/moss_ref/へ配置、Moss-Image-Editのアダプター重みを別途取得して配置した後、ComfyUIを再起動してworkflows/MossRef_Anime_TextRef_v1.jsonを読み込む、というものです。READMEは初期設定例としてtarget_strength 0.85、KSampler CFG 3.5、30〜35 stepsを挙げています。

## 変更履歴

- 2026-12-05: 初回登録
