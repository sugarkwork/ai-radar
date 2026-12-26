---
name: "VideoIntoBlenderModel (v2bm)"
genre: "3d-motion"
url: "https://github.com/s0ck3t/VideoIntoBlenderModel"
repo: "s0ck3t/VideoIntoBlenderModel"
license: "Apache-2.0"
stars: 22
language: "Python"
created: "2026-10-16"
updated: "2026-11-03"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 64846
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べる抽出済みモーションデータの個別保存・後日の再利用、および投稿記載の一連の操作手順は、提供されたREADME部分では確認できない。READMEの機能説明は作者による記述であり、独立した実機検証ではない。対応言語は不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Maxdkhye/status/2136782698811408652"]
fetched_at: "2026-12-26T16:01:31.652785+00:00"
---

# VideoIntoBlenderModel (v2bm)

## 出来ること

- 公式READMEは、単眼動画から全身の人間の動きを抽出し、スキニング済みの3D人型キャラクターへ転送して、Blenderなどで利用できるGLBとして出力する機能を説明している。Blender 4.2以降および5.2 LTS向け拡張も案内されている。これらはREADME上の機能説明で、独立した動作確認ではない。

## 目的・背景

- 人間の動きをキャラクターへ転送するローカル処理のパイプラインとして紹介されている。投稿者は、動きを保存して別キャラクターへ再利用する用途を提案しているが、提供されたREADME部分ではその保存・再利用手順を確認できない。

## 依存関係

- README記載の必須条件はPython 3.10以降（3.10〜3.13対応）。FFmpegは推奨で、なくてもOpenCVによる出力へフォールバックすると説明されている。

## 実行条件

- READMEはWindows、macOS、LinuxでのPython対応を記載し、CPUでのローカル実行を説明している。NVIDIA CUDA GPUとApple Silicon MPSも選択肢として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README冒頭の範囲では、リポジトリを取得してインストールし、動画からキャラクターへ動きを転送する流れが案内されている。提供されたREADME部分には、実行コマンドを含む具体的な手順本文がないため、詳細な操作は確認できない。

## 変更履歴

- 2026-12-26: 初回登録
