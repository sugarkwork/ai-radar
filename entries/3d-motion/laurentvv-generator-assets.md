---
name: "Generator Assets"
genre: "3d-motion"
url: "https://github.com/laurentvv/generator-assets"
repo: "laurentvv/generator-assets"
license: "MIT"
stars: 11
language: "Python"
created: "2026-08-25"
updated: "2026-12-31"
forks: 1
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 90678
archived: false
flags: ["unverified"]
risk_notes: "READMEは83ワークフロー、Python 3.12+、Blender 5.x headless、Vulkan対応GPU等を掲げているが、実行環境での再現性・性能は未確認。README内の依存関係、全ワークフローの利用条件は提示された本文だけでは網羅的に確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2137760520061251782"]
fetched_at: "2027-01-01T04:15:10.609967+00:00"
---

# Generator Assets

## 出来ること

- READMEでは、GodotとBlender向けのゲーム素材をローカルで生成するCLIとして紹介されています。3D関連では、Blenderをヘッドレス実行してパラメトリック形状を作るワークフロー、画像からTRELLIS.2またはPixal3DでGLBを作るワークフロー、PBRマテリアルの生成とGodot `.tres` への出力、360度スカイボックス生成を掲げています。マテリアルの説明ではAlbedo、Normal、Roughness、Height、AOを扱い、Godot ORMリソースへのパックも記載されています。これらはREADMEの機能説明であり、独立した動作検証ではありません。

## 目的・背景

- READMEは、ローカル環境でゲーム・映像向け素材を生成し、GodotやBlenderで利用できる形式へ出力することを目的として説明しています。AI生成フレームワークの依存関係やCUDAへの依存を課題として挙げ、VulkanとGGUFを使うローカル処理を掲げています。READMEにある性能、完全ローカル動作、対応ハードウェア等の主張は作者側の説明です。

## 依存関係

- READMEの概要にはPython 3.12以上、Vulkan、C++エンジン群（sd-cli、audio.cpp、llama.cpp、trellis.cpp）が記載されています。個々の3Dワークフローで必要なモデル、追加依存関係、取得手順は提供されたREADME本文の範囲では確定できません。

## 実行条件

- READMEはBlender 5.xのヘッドレス実行と、AMD Radeon、Intel Arc、NVIDIAのVulkanハードウェアを掲げています。実際のGPU別互換性、VRAM要件、OS別条件、処理時間は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME抜粋にはCLIの具体的なインストール・実行コマンドが含まれていないため、再現可能な最短手順は記載できません。

## 変更履歴

- 2027-01-01: 初回登録
