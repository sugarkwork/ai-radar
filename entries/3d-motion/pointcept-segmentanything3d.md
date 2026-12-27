---
name: "Segment Anything 3D (SAM3D)"
genre: "3d-motion"
url: "https://github.com/Pointcept/SegmentAnything3D"
repo: "Pointcept/SegmentAnything3D"
license: "MIT"
stars: 1394
language: "Python"
created: "2023-04-17"
updated: "2024-04-21"
forks: 85
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12785
archived: false
flags: ["unverified"]
risk_notes: "READMEではプロジェクトを「still in progress」と説明しています。記載された処理結果の独立検証や実用上の再現性は確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2136960260703412613"]
fetched_at: "2026-12-27T16:30:51.162939+00:00"
---

# Segment Anything 3D (SAM3D)

## 出来ること

- READMEでは、SAMで2Dフレームのセグメンテーションマスクを生成し、深度情報を使って3D空間へ対応付ける手順を説明しています。隣接点群を統合し、領域統合を行った後、Felzenszwalb–HuttenlocherのGraph Based Image Segmentationによる結果と統合して最終結果を得る構成です。

## 目的・背景

- 作者は、2D画像のセグメンテーション情報を3D空間へ転送して3D認識に拡張し、従来型およびオープンワールドの3D認識に役立てることを目指すと説明しています。READMEにはプロジェクトは開発中とあります。

## 依存関係

- README記載の環境構築ではPython 3.8、PyTorch 1.11.0、torchvision 0.12.0、torchaudio 0.11.0、CUDA Toolkit 11.3を指定し、plyfile、scikit-image、opencv-python、open3d、imageio、Segment Anythingを導入します。libs/pointopsのセットアップも必要です。

## 実行条件

- READMEのデータ準備手順はScanNet v2を対象とし、点群データとRGB-Dデータを前処理します。実行例ではRGBデータ、点群データ、保存先、SAMチェックポイントのパスを指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、環境とlibs/pointopsをセットアップし、ScanNet v2の点群・RGB-Dデータを準備します。その後、`python sam3d.py --rgb_path $RGB_PATH --data_path $DATA_PATH --save_path $SAVE_PATH --save_2dmask_path $SAVE_2DMASK_PATH --sam_checkpoint_path $SAM_CHECKPOINT_PATH` を実行します。

## 変更履歴

- 2026-12-27: 初回登録
