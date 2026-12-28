---
name: "ReFrameVideo"
genre: "video-gen"
url: "https://github.com/VoidEclipseAI/ReFrameVideo"
repo: "VoidEclipseAI/ReFrameVideo"
license: "AGPL-3.0"
stars: 47
language: "JavaScript"
created: "2026-11-18"
updated: "2026-12-28"
forks: 5
open_issues: 0
commits_30d: 29
commit_cadence: "daily"
commits_90d: 36
size_kb: 3201
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・性能・所要時間は作者による説明で、独立した動作確認や実測ではない。READMEではWindowsのみを完全にテスト済みとしており、Linux/macOSの実用性は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2130583499254190397"]
fetched_at: "2026-12-28T18:11:38.436355+00:00"
---

# ReFrameVideo

## 出来ること

- 既存動画から人物や物体をレイヤー化して移動・拡大縮小・反転・非表示にし、画角の拡張やクロップ、マスク指定を行って動画全体を再生成する。カメラ移動やレイヤー・背景のアニメーション、参照画像の生成、長い動画の分割編集、ComfyUIワークフローの利用・エクスポートにも対応するとREADMEに記載されている。作者は3D再構成を行わず、編集内容と参照からもっともらしい映像を生成すると説明している。

## 目的・背景

- 既存動画の画面内要素をレイヤーとして編集し、その変更を動画全体に反映するためのオープンソースツール。編集画面がレイヤー操作、フレーム単位のマスク確認、タイムライン操作を必要とするため、作者はComfyUIのノード画面ではなく独立したエディターとして構成したと説明している。

## 依存関係

- READMEの導入手順ではPython 3.10以上、PATH上のFFmpeg、ComfyUIとインストールガイド記載のモデルが必要。ComfyUIに付属のカスタムノードを配置し、ReFrameVideo LoRAをComfyUIのmodels/loras/に置く。

## 実行条件

- Windowsではstart.batを起動し、初回起動時に依存関係をインストールする。Linux/macOSでは仮想環境を作り、requirements.txtから依存関係を入れてstart.pyを起動する手順がREADMEにある。初回起動時にComfyUIのアドレスを入力する。READMEではWindowsのみ完全にテスト済みとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIにインストールガイド記載のモデルを用意し、ReFrameVideoのカスタムノードとLoRAを配置してアプリを起動する。動画を読み込み、Layersでpersonやcupなどを検出してレイヤー化し、必要なら統合する。レイヤーを縮小しFrameで比率を変更、Maskで再描画範囲を確認する。必要に応じてFirst frameを生成・選択し、Generate videoを実行する。READMEの例ではLoRA 1.0とPika H3 Flex高速化LoRA、6 stepsを推奨し、空のプロンプトでもよいとしている。

## 変更履歴

- 2026-12-28: 初回登録
