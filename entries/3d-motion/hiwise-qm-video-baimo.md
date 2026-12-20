---
name: "qm-video-baimo — Local 3D Sculptural White-Clay Video Pipeline"
genre: "3d-motion"
url: "https://github.com/hiwise/qm-video-baimo"
flags: ["unverified"]
risk_notes: "READMEにあるRTX 5060 8GBでのローカル処理やデモの出力・所要時間に関する説明は作者による記載で、独立した実機検証は未確認。実用性・再現性も未確認。 GitHub APIでライセンスを確認できていません。"
repo: "hiwise/qm-video-baimo"
stars: 19
forks: 5
open_issues: 0
size_kb: 16068
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/hiwise_aigc/status/2134574535286411639"]
fetched_at: "2026-12-20T20:13:32.842446+00:00"
---

# qm-video-baimo — Local 3D Sculptural White-Clay Video Pipeline

## 出来ること

- READMEの説明では、動画から人物検出・全身ポーズ推定とSAM 3D Body MHR抽出を行い、形状やリグを調整してBlenderで白い粘土風の人物映像をレンダリングし、FFmpegで動画にまとめるローカル向けパイプライン。白い粘土風の人物、衣服、髪、グリーンスクリーンなどを扱う。

## 目的・背景

- READMEは、外部のAI動画生成モデルに頼らず、3D人物ポーズ、表情、髪、布シミュレーション、グリーンスクリーン映像をローカルGPU上で処理する構成として説明している。

## 依存関係

- README記載の構成はPython 3.12、NumPy、SciPy、Pillow、PyTorch、OpenCV、rtmlib、ONNX Runtime、Blender 5.x、FFmpeg/ffprobe。ローカルモデル重みとしてSAM 3D Bodyのチェックポイント等とYOLOX・RTMWのチェックポイントを挙げている。

## 実行条件

- READMEはWindows + PowerShell 5.1を案内し、Blender 5.4.0-alphaとNVIDIA RTX 5060 8GBの環境例を記載。GPU空きVRAMが2000 MiB未満、またはGPU使用率が30%超の場合はレンダリングを開始しないというガードも説明している。これらの環境例や挙動はREADMEの記載であり、独立検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの標準手順は、(1) run_baomo.pyで環境・GPUを確認、(2) --stage extractで動画からポーズを抽出しqa_extract_2d.pngを確認、(3) --stage refineで形状・衣服・表情・髪・フレーミングを調整、(4) コード変更後に指定のunittestスクリプトを実行、(5)以降のレンダリング・出力工程を続ける、という流れ。各段階は動画ごとの専用workspaceを使うようREADMEに記載されている。

## 変更履歴

- 2026-12-20: 初回登録
