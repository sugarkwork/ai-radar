---
name: "Stable Diffusion WebUI Forge - Neo"
genre: "image-gen"
url: "https://github.com/AndyAnttle/sd-webui-forge-classic-extended"
repo: "AndyAnttle/sd-webui-forge-classic-extended"
stars: 0
forks: 0
open_issues: 0
size_kb: 76152
language: "Python"
created: "2026-10-11"
updated: "2026-12-16"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134623864193737198"]
fetched_at: "2026-12-20T23:52:58.669035+00:00"
---

# Stable Diffusion WebUI Forge - Neo

## 出来ること

- READMEによると、MiniMax-H3でテキスト・画像から音声付き動画を生成できる。Ideogram 4 Studioでは領域、背景、スタイルを指定して構造化プロンプトを作成できる。AuraFlow、Pony v7、MOSS-Imageなどにも対応すると説明されている。

## 目的・背景

- Forgeのlatest版を継続し、最新モデルをGUIから利用しやすくすることを目的とした派生プロジェクト。

## 依存関係

- MiniMax-H3にはQwen3-VL 32Bテキストエンコーダー、動画用・音声用VAE、MP4出力用FFmpegが必要とされる。Ideogram 4にはFlux2系VAEと指定のQwen3-VLエンコーダーが必要とされる。

## 実行条件

- READMEでは24GB GPU利用時にMiniMax-H3のテキストエンコーダーを別GPUへ配置する方法を説明している。単一GPUではモデルの転送が繰り返される。OS要件と全依存パッケージは添付範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MiniMax-H3のモデルと指定の3モジュールを用意し、VAE / Text Encoderで選択する。Settings/Presetsでminimax-h3を選び、txt2imgのMiniMax H3パネルでVideoを指定する。作者は初回設定例として512×288、56フレーム、20ステップを提示している。Ideogram 4ではIdeogram4プリセットを選び、Ideogram 4 Studioで領域と背景を指定する。

## 変更履歴

- 2026-12-21: 初回登録
