---
name: "The Anime Scripter"
genre: "video-gen"
url: "https://github.com/NevermindNilas/TheAnimeScripter"
repo: "NevermindNilas/TheAnimeScripter"
license: "AGPL-3.0"
stars: 371
language: "Python"
created: "2023-11-14"
updated: "2026-12-27"
forks: 19
open_issues: 6
commits_30d: 90
commit_cadence: "daily"
commits_90d: 100
size_kb: 12303
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値や機能効果は作者の説明であり、独立実測ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137088592468193691"]
fetched_at: "2026-12-27T16:24:57.169513+00:00"
---

# The Anime Scripter

## 出来ること

- 動画の復元、アップスケール、フレーム補間、重複フレーム処理、深度推定、セグメンテーション、シーン検出、手ぶれ補正などをCLI・デスクトップアプリ・After Effectsパネルから実行できるとREADMEに記載。複数処理を一つのパイプラインで連結し、中間動画ファイルを作らず処理する設計とされる。

## 目的・背景

- アニメ映像では同じ絵を複数フレーム保持することがあり、通常の補間でその保持区間を新しい動きとして扱う場合がある。READMEでは `--smooth_dedup` による保持フレームを考慮した補間、`--scenechange` によるカット時のフレーム保持、`--mask` によるHUDや字幕の変形抑制を説明している。これらはREADME上の作者説明で、独立検証は未確認。

## 依存関係

- READMEにはCUDA、TensorRT、DirectML、OpenVINO、NCNN/Vulkan、Apple Silicon MPS、AMD ROCmなどのバックエンドが記載されている。初回利用時にモデルをダウンロードすると説明されている。方式やハードウェアにより必要条件が異なる。

## 実行条件

- 配布形態はWindows・macOS・Linux向けのStandalone、Windows・macOS向けAfter Effects 2022以降パネル、Windows・macOS 15以降（Apple Silicon）・Linux x86_64向けCLI。READMEではNVIDIA RTX 30以降で一部の `-kernel` backendを利用可能とし、Apple SiliconではMPS、AMDでは条件に応じてDirectMLまたはROCmを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLI例: `tas --input episode.mp4 --smooth_dedup`。READMEはこれを、2コマ保持のアニメを同じ長さのまま滑らかにし、カットをそのままにする例として掲載している。Windows CLIのインストーラー例は `iwr -useb https://tas.nevermindnilas.dev/install.ps1 | iex`。

## 変更履歴

- 2026-12-27: 初回登録
