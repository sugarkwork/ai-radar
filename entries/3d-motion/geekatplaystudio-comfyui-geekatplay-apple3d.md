---
name: "ComfyUI-Geekatplay-Apple3D"
genre: "3d-motion"
url: "https://github.com/GeekatplayStudio/ComfyUI-Geekatplay-Apple3D"
repo: "GeekatplayStudio/ComfyUI-Geekatplay-Apple3D"
license: "unknown"
stars: 8
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 708
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137035746959929569"]
fetched_at: "2026-12-27T13:34:23.901134+00:00"
---

# ComfyUI-Geekatplay-Apple3D

## 出来ること

- ComfyUIでApple FLiToを使い、画像・テキスト・複数参照画像から3D Gaussian Splat（PLY/SPLAT）またはメッシュ（GLB/OBJ）を生成するワークフローを含む。READMEでは、複数参照画像をひとつのビューにまとめてから再構成する構成や、メッシュのポリゴン数調整、背景除去、出力先設定も説明している。処理速度や生成品質の記述はREADME上の作者による説明で、独立検証ではない。

## 目的・背景

- Apple FLiToの3D生成をComfyUIのノードとワークフローから利用し、メッシュやGaussian Splatを書き出すためのリポジトリ。READMEでは、出力メッシュを修復作業に使える状態にすることやMeshwright Studioへの受け渡しを目的として挙げている。

## 依存関係

- README記載の主な依存はComfyUI、Appleのml-flitoランタイムとTRELLIS/FlexiCubesサブモジュール、Python依存パッケージ、FLiToチェックポイント。補助機能にはBiRefNetまたはrembg、テキスト生成・複数参照ワークフローには対応するComfyUIモデルが必要。DINOv2の重みは初回実行時にPyTorch Hubがキャッシュすると記載。

## 実行条件

- README記載の条件はWindows 10/11 64-bit、ComfyUI v0.49.0以降、NVIDIA CUDA GPU。16～24 GB VRAMを推奨し、RTX 3090 24 GBでのテストを作者が記載している。必要ディスク容量は約5.5 GBとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのcustom_nodesへリポジトリをcloneし、install_geekatplay_apple3d.batを実行、ComfyUIを再起動する。必要なFLiToチェックポイントをComfyUI/models/flito/に配置し、Add NodeメニューにGeekatplay/Apple3Dカテゴリが表示されることを確認する。READMEには手動インストール手順とsetup_models.py --verify-onlyによる確認方法も記載されている。

## 変更履歴

- 2026-12-27: 初回登録
