---
name: "ComfyUI LongCat Avatar 1.6 (PixelAI Labs)"
genre: "video-gen"
url: "https://github.com/Pixelailabs/ComfyUI-LongCat-Avatar-PixelAILabs"
repo: "Pixelailabs/ComfyUI-LongCat-Avatar-PixelAILabs"
license: "MIT"
stars: 16
language: "Python"
created: "2026-11-18"
updated: "2026-11-18"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 13629
archived: false
flags: ["unverified"]
risk_notes: "RTX 5090での速度・メモリ値、低VRAM/RAM時の挙動、未テストGPUでの動作は作者のREADME記載であり、独立確認されていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/toyxyz3/status/2123334489371988452"]
fetched_at: "2026-12-24T22:36:56.467455+00:00"
---

# ComfyUI LongCat Avatar 1.6 (PixelAI Labs)

## 出来ること

- ComfyUIにLongCat-Video-Avatar 1.6用ノードを追加し、写真1枚と音声からリップシンクするアバター動画を生成するワークフローを提供。READMEには1.5/1.6、INT8/bf16の読み込み、音声特徴量化、任意のボーカル抽出、ウィンドウ単位の動画生成が記載されている。

## 目的・背景

- LongCat-Video-Avatar 1.6をComfyUIで利用するためのノードとサンプルワークフロー。READMEは1枚の写真と音声から話すアバター動画を作る用途を説明している。

## 依存関係

- ComfyUI、README記載のPython依存パッケージ（requirements.txt）、UMT5系テキストエンコーダーが必要。モデルローダーとWhisperローダーが初回実行時に関連モデルをダウンロードすると説明されている。SageAttentionは速度向上向けの任意導入として記載。

## 実行条件

- READMEではRTX 5090（32 GB VRAM）、64 GB RAM、Windows、480pでの作者測定例を掲載。ストリーミング設定ではモデル本体が約13 GBを割り当てたとの記載があり、32 GB RAMは余裕が少ないとしている。32 GB未満のGPUは未テスト。これらは作者の記載で、独立確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI ManagerからGit URLで導入するか、ComfyUI/custom_nodesにリポジトリをcloneして、ComfyUIで使うPythonからrequirements.txtをインストールする。2. ワークフローのModel LoaderとWhisper Loaderで必要モデルを初回取得する。UMT5テキストエンコーダーをmodels/text_encodersに配置する。3. example_workflows/LongCat_Avatar_1.6_PixelAILabs.jsonをComfyUIに読み込む。4. 写真と音声を指定し、人物・場所・カメラについて短くプロンプトを書いて実行する。

## 変更履歴

- 2026-12-24: 初回登録
