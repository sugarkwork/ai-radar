---
name: "pixelmon"
genre: "image-gen"
url: "https://github.com/grymmjack/pixelmon"
repo: "grymmjack/pixelmon"
license: "MIT"
stars: 66
language: "Python"
created: "2026-06-12"
updated: "2026-11-04"
forks: 3
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 100
size_kb: 32805
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119761922476360171"]
fetched_at: "2026-11-24T19:15:13.472193+00:00"
---

# pixelmon

> 出典の確認日時: 2026-11-24 19:14 UTC ～ 2026-11-24 19:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- テキストプロンプトからピクセルアートのスプライトを生成します。READMEでは、パレット・ディザ・スタイル指定、背景透過、タイル、画像編集、スプライトアニメーション、3Dモデル生成、バッチ処理、GUIなどを機能として説明しています。

## 目的・背景

- ゲーム向け画像の生成・編集を行うCLIとGUIです。READMEによると、ComfyUI、Stable Diffusion XL、Pixel Art XL LoRAを使い、生成画像を指定サイズへ縮小して色をパレットに合わせます。

## 依存関係

- README記載の生成構成はComfyUI、Stable Diffusion XL、Pixel Art XL LoRAです。選択する機能により追加モデルを利用する記述もあります。個別機能の全依存関係はこのREADME抜粋だけでは確認できません。

## 実行条件

- READMEはNVIDIA（CUDA）、AMD（ROCm）、CPUを挙げ、インストーラーがGPUを自動検出すると説明しています。macOS Apple Silicon/MPSなどのプラットフォーム別ガイドへの案内もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は `./install.sh`、`./download-models.sh`、`pixelmon "a fierce dragon"` です。例として `pixelmon "a knight" --palette PICO-8 --size 32 --transparent` も示されています。

## 変更履歴

- 2026-12-05: 初回登録
