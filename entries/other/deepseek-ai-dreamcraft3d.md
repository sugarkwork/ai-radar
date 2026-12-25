---
name: "DreamCraft3D"
genre: "other"
url: "https://github.com/deepseek-ai/DreamCraft3D"
repo: "deepseek-ai/DreamCraft3D"
stars: 3046
forks: 363
open_issues: 35
size_kb: 69474
language: "Python"
created: "2023-10-23"
updated: "2025-04-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133638367992533028"]
fetched_at: "2026-12-25T02:01:00.935571+00:00"
---

# DreamCraft3D

## 出来ること

- 参照画像とプロンプトを入力し、形状の生成、形状の精 refinement、テクスチャの精 refinement を段階的に行う。テクスチャ付きメッシュをOBJとMTLとして出力できる。著者は視点依存の拡散モデルとシーン専用のDreamBoothを使い、視点間の整合性と表面の品質を改善すると説明している。

## 目的・背景

- 単一の2D参照画像から3D物体を生成する研究実装。形状段階では視点依存の拡散モデルを利用し、テクスチャ段階では生成中の3Dシーンのレンダリングで個別の拡散モデルを学習する。著者は両者を交互に最適化する手法をBootstrapped Score Distillationと呼んでいる。

## 依存関係

- threestudio、PyTorch、requirements.txt記載の依存パッケージ、Zero123、Omnidataの深度・法線モデルを使用する。ninjaはCUDA拡張のコンパイル高速化向けの任意依存。Stage 1でJanus問題が生じた場合の任意手順にはZero123++とDeepFloydのDreamBooth LoRA学習が記載されている。

## 実行条件

- READMEはNVIDIA GPUのVRAM 20GB以上、CUDA、Python 3.8以上、PyTorch 1.12以上を要求する。著者のテスト環境はtorch 1.12.1+cu113と2.0.0+cu118。既定設定は40GBのA100で実行したと記載され、メモリ削減にはレンダリング解像度を下げる例がある。OSと自然言語の対応範囲は添付READMEでは明示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- threestudio環境とPyTorchを準備し、pip install -r requirements.txtを実行する。Zero123をload/zero123/に配置し、Omnidataの深度・法線チェックポイントを用意する。python preprocess_image.py /path/to/image.png --recenter で前処理する。READMEのQuickstartに従い、dreamcraft3d-coarse-nerf、dreamcraft3d-coarse-neus、dreamcraft3d-geometry、dreamcraft3d-textureの設定を順に実行し、前段のチェックポイントを渡す。最後に--exportとsystem.exporter_type=mesh-exporterを指定してOBJとMTLを出力する。

## 変更履歴

- 2026-12-25: 初回登録
