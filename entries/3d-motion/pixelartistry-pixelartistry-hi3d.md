---
name: "PixelArtistry-Hi3D"
genre: "3d-motion"
url: "https://github.com/pixelartistry/PixelArtistry-Hi3D"
flags: ["unverified"]
risk_notes: "READMEは末尾が途中で切れており、Workflow 04の出力説明の続きは確認できない。VRAM、所要時間、穴数などの数値や品質評価はREADME作者の記述で、独立検証済みではない。ライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
repo: "pixelartistry/PixelArtistry-Hi3D"
stars: 77
forks: 7
open_issues: 3
size_kb: 2653
language: "Batchfile"
created: "2026-11-16"
updated: "2026-11-27"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 12
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NotInYourFeed/status/2132305827897700809"]
fetched_at: "2026-12-26T21:41:32.646566+00:00"
---

# PixelArtistry-Hi3D

## 出来ること

- ComfyUIで、1枚の画像からTRELLIS.2またはPixal3Dで粗い3Dモデルを作り、Hi3Dの512・1024・1536解像度パスで精細化するワークフローを提供する。既存の粗いメッシュと元画像から精細化する手順もある。Workflow 04は画像からTRELLIS.2、Hi3D、約12,000三角形への低ポリ化、Hi3Dメッシュからの法線マップ生成、UltraTexによる色・metal/roughness設定を経てGLBを出力する構成として説明されている。

## 目的・背景

- READMEは、細部のある3DメッシュをComfyUIで生成・精細化し、低ポリのゲーム用キャラクターにテクスチャを付けるワークフローを示す。作者は、Workflow 04について画像からテクスチャ付きゲームキャラクターまでを一度に処理するパイプラインとして説明している。

## 依存関係

- README記載の構成では、Hi3DノードはAeroXのComfyUIノードの固定版227d18fを使用し、追加Pythonパッケージは不要とされる。画像から3Dを作るWorkflow 01・04にはTRELLIS.2、Pixal3D、shape VAE、DINOv3、MoGeのモデルが必要。Workflow 04には別配布のAnimated-Characters pack由来のノードとモデル、ComfyUI-GGUF、Blenderも必要と説明されている。

## 実行条件

- README記載の要件はWindows、NVIDIA GPU 6 GB以上、ComfyUI v0.42.0以上（作者のテスト環境はv0.45.4）、RAM 16 GB。Hi3D重みはint8 4.3 GBまたはfp16 7.7 GBで、画像から3Dを作るモデル群に約14 GBの追加ディスク容量が必要とされる。Workflow 04ではBlenderの実行ファイルパスを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubページからZIPを取得して展開し、ComfyUI-Easy-Installの`Add-Ons`内、またはportable版ComfyUIの`python_embeded`隣に置く。2. ComfyUIを終了し`Install-Hi3D.bat`を実行する。必要に応じてint8/fp16重みと画像から3Dを作るモデル群を選択する。3. ComfyUIを起動し、`PixelArtistry_Hi3D_01_Image_to_Hi3D`を開いて画像を読み込んで実行する。Workflow 04はAnimated-Characters packも導入し、Blender pathを設定して実行する。

## 変更履歴

- 2026-12-26: 初回登録
