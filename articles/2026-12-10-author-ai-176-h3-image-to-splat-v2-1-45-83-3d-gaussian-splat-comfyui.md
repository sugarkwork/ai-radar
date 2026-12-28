---
name: "生成AI研究室(176) H3 Image-to-Splat v2——写真1枚から、真下-45°〜真上+83°まで回せる3D Gaussian SplatをComfyUIの中で作って見る"
genre: "3d-motion"
url: "https://make-profit.net/2026/12/10/genai-lab-176-h3-image-to-splat-v2-comfyui-h3-splat-0-2-0-single-photo-to-full-sphere-3d-gaussian-splat-minus-45-to-plus-83-deg-depth-clay-camera-guides-birefnet-vggt-1b-gsplat-mcmc-stage-2-psnr-19-98/"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "PSNR・所要時間・VRAM値は配布者側の作例・報告値で、記事執筆者は実行していない。記事と配布元READMEの記述は照合できたが、実用時の再現性は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Phantom_202601/status/2130735212695003445"]
fetched_at: "2026-12-28T09:19:49.935916+00:00"
---

# 生成AI研究室(176) H3 Image-to-Splat v2——写真1枚から、真下-45°〜真上+83°まで回せる3D Gaussian SplatをComfyUIの中で作って見る

## テーマ

- ComfyUI向けH3 Image-to-Splat v2の工程と実行条件を解説する記事。写真1枚からの3D Gaussian Splat生成について、周回映像の作成、マット処理、カメラ推定、学習、仕上げ、ノード内プレビューまでを説明している。

## 著者の主張

- 記事の説明では、入力写真をBiRefNetで切り抜いて床や影のない中間グレーの空間に置き、MiniMax H3で目線・高角度・俯瞰・下面の周回映像を生成する。粗いSplatから深度クレイのカメラ案内を作り、VGGT-1Bでカメラを推定、gsplatのMCMC 3DGSで学習する。Stage 2では5リングを2MPで描き直して再学習し、ノード内のWebGL2ビューアで確認する。記事はRTX 5090での所要時間38〜45分、VRAM 24〜32GB、作例のheld-out PSNR 19.98から23.40 dBへの変化を配布者の報告として紹介している。記事執筆者自身は実行していないと明記。

## 裏取り・注意点

- 公式GitHub READMEとHugging Faceの配布元モデルカードで、v2の主要工程、Stage 2、ノード内ビューア、RTX 5090での時間目安、実行要件を照合した。READMEは最新のComfyUI core、NVIDIA GPU、約24〜32GB VRAM、CUDA toolkitのnvcc、ffmpeg/ffprobeを記載し、Windowsは未検証としている。配布元資料もStage 2のPSNR値を作例の値として掲載しているため、独立した再現結果として扱わない。ノード・ワークフローのMIT表記は、VGGT-1BのCC-BY-NC 4.0やMiniMax H3のcommunity licenseなど、依存モデルの条件とは別。記事と配布元資料を照合した範囲で、記事の主要な工程・要件に明確な食い違いは見当たらなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（2026-12-10公開）: https://make-profit.net/2026/12/10/genai-lab-176-h3-image-to-splat-v2-comfyui-h3-splat-0-2-0-single-photo-to-full-sphere-3d-gaussian-splat-minus-45-to-plus-83-deg-depth-clay-camera-guides-birefnet-vggt-1b-gsplat-mcmc-stage-2-psnr-19-98/
公式GitHub README: https://github.com/tazmannner/ComfyUI-H3-Splat
配布元モデルカード: https://huggingface.co/tazmannner/H3-Image-to-Splat

## 変更履歴

- 2026-12-28: 初回登録
