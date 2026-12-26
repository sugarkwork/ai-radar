---
name: "PixelArtGenerator（pixelgen / PixelGen Forge）"
genre: "image-gen"
url: "https://github.com/Havi-Dorgeir/PixelArtGenerator"
repo: "Havi-Dorgeir/PixelArtGenerator"
stars: 2
forks: 0
open_issues: 0
size_kb: 1113
language: "Python"
created: "2026-12-15"
updated: "2026-12-26"
archived: false
license: "unknown"
commits_30d: 48
commits_90d: 48
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136869658745573777"]
fetched_at: "2026-12-26T22:41:18.652194+00:00"
---

# PixelArtGenerator（pixelgen / PixelGen Forge）

## 出来ること

- READMEによると、プロンプトまたはYAML manifestからComfyUIで画像を生成し、整数ピクセルグリッドへのスナップとインデックスパレット処理を行う。idle、walk、hit、deathなどのアニメーションを生成し、`.aseprite`、スプライトシート、JSON atlasを出力する。ゲームエンジン向け出力やローカルWeb UIも記載されている。これらの機能・効果はREADME上の説明で、独立した実機検証はしていない。

## 目的・背景

- READMEは、生成画像のピクセルサイズの不一致、半透明の縁、色数の制御、アニメーション間の形状変化を課題として挙げ、Pythonによるグリッド・アルファ・パレット処理と手続き型アニメーションで扱う設計を説明している。

## 依存関係

- README記載の主な要件はPython 3.12以上、uv、ローカルComfyUI、Aseprite CLI。ComfyUI用にSDXL base、pixel-art-xl LoRA、scribble/depth ControlNet、IP-Adapter関連モデルが列挙されている。NVIDIA GPUとVRAM 8 GB以上も要件として記載。

## 実行条件

- READMEではWindows用の起動バッチと、uvを使うCLI手順を案内している。ComfyUIおよびAsepriteのローカル導入が必要。`--use-3d`用のHunyuan3Dモデルは任意と記載。実行環境での動作確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI例：`uv sync`で依存関係を導入し、`uv run pixelgen list-styles`でスタイルを確認する。キャラクター生成例は `uv run pixelgen hero "armored viking warrior" --name viking --style snes_topdown --animations idle,walk,hit,death`。READMEの手順を掲載したもので、再現性は未確認。

## 変更履歴

- 2026-12-26: 初回登録
