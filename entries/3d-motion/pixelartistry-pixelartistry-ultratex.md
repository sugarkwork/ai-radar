---
name: "PixelArtistry UltraTex for ComfyUI"
genre: "3d-motion"
url: "https://github.com/pixelartistry/PixelArtistry-UltraTex"
repo: "pixelartistry/PixelArtistry-UltraTex"
license: "unknown"
stars: 79
language: "Batchfile"
created: "2026-10-11"
updated: "2026-11-27"
forks: 3
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 9
size_kb: 860
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順・必要環境・設定値を記載した。実用結果や再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131826419928015142"]
fetched_at: "2026-12-27T07:49:02.925733+00:00"
---

# PixelArtistry UltraTex for ComfyUI

## 出来ること

- READMEによると、UltraTexは未テクスチャのGLB・OBJ・PLYメッシュに、1枚の正面参照画像からテクスチャを生成するComfyUIワークフロー集。標準版は6視点でアルベドを描画し、metallic-roughness LoRAを使う第2パスを経て、テクスチャ付きGLBとアルベド・ORMのPNGを書き出す。高度版は45度の4視点を加えた計10視点で処理する。低VRAM向けGGUF版も用意されている。

## 目的・背景

- メッシュ生成ではなく既存メッシュのテクスチャ化が目的。READMEでは、Trellis2は不要で、利用者自身のスカルプトを含む未テクスチャメッシュを入力できるとしている。

## 依存関係

- ComfyUI、UltraTexノード、Pythonパッケージ、および指定モデルが必要。README記載の導入手順はWindows向け。標準・高度版の目安はNVIDIA GPU 12～16 GB、低VRAM版は6～8 GB。fp8モデルに約25 GBのディスク容量、GGUF版にはさらに約11 GBが必要とREADMEにある。低VRAM版では追加ノード、ggufパッケージ、GGUFモデルも必要。

## 実行条件

- READMEはWindows、NVIDIA GPU、2026年10月時点の新しいComfyUIを要件として記載。標準・高度版はfp8モデル単体で約9 GB VRAM、16 GBカードでのテスト記載がある。導入時はComfyUIを閉じ、インストーラーを実行してから再起動する手順。fp8モデルはHugging Faceでライセンス受諾と無料Readトークン作成が必要とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの推奨手順に従いComfyUI-Easy-InstallへリポジトリZIPを展開し、Install-UltraTex.batを実行する。手動導入ではREADME記載のコミットに固定したUltraTexノードを取得し、requirements.txtをインストールする。2. 指定されたモデルを各modelsフォルダへ配置する。3. ワークフローJSONをComfyUIへ読み込み、未テクスチャのGLB・OBJ・PLYと正面参照画像を入力する。4. 標準版ではアルベド解像度1024（テスト）または2048（最終用）、UV方式comfy_gpuまたは既存UVを使うkeep_existing、ベイク解像度2048を設定する。高度版では3か所の解像度を揃え、Pass 2 denoiseを0.6、keep_aboveを0.75に設定する。これらはREADME掲載値で、再現結果は独立確認していない。

## 変更履歴

- 2026-12-27: 初回登録
