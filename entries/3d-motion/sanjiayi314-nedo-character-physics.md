---
name: "NeDO Character Physics"
genre: "3d-motion"
url: "https://github.com/sanjiayi314/nedo-character-physics"
repo: "sanjiayi314/nedo-character-physics"
license: "Apache-2.0"
stars: 13
language: "Python"
created: "2026-12-10"
updated: "2026-12-20"
forks: 1
open_issues: 8
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 16863
archived: false
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/dextune/status/2134650026341056557"]
fetched_at: "2026-12-20T19:12:22.177325+00:00"
---

# NeDO Character Physics

## 出来ること

- 公式READMEによると、リグ付きキャラクターの柔らかい部位と衣服の相互作用を計算するBlenderアドオン。ソフト領域のケージと衝突用プロキシを作成し、硬さや減衰を調整できる。計算後の動きをAlembicまたはUSDで書き出す手順も記載されている。これらはREADMEの説明であり、独立した動作検証結果ではない。

## 目的・背景

- 衣服が柔らかい身体部位を押したり滑ったりする動きと、その反作用を扱うことを目的とする。READMEは上流のnedo物理ソルバーを基盤としていると説明している。

## 依存関係

- ローカル計算にはPython 3.11以降、NVIDIA CUDA対応のtorch、scipy、numpy、wildmeshingまたはpytetwild、上流nedo、warp-lang、および.pt重みが必要とREADMEに記載。Colab Directでは認証済みのGoogle Colab向けgpudock-core Python環境、Folder / Drive SyncではColabワーカーノートブックと同期フォルダーが必要とされる。

## 実行条件

- README記載の対応環境はBlender 4.2 LTSから5.x、Windows・macOS・Linux。ローカル計算にはNVIDIA CUDA GPUが必要で、READMEはWindows AMD OpenCLを実験的プレビューとして挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから `blender_nedo-0.7.0.zip` を取得する。2. Blenderの `Edit > Preferences > Get Extensions` を開き、右上メニューの `Install from Disk...` からZIPを選ぶ。3. 3D Viewportで `N` を押し、`NeDO Physics` タブを開く。4. Express Modeでは `Auto-Detect Scene`、柔らかさや衣服の設定、`One-Click Prepare`、計算範囲とバックエンドの設定、`Solve` の順に操作する。手順は公式READMEの記載に基づく。

## 変更履歴

- 2026-12-20: 初回登録
