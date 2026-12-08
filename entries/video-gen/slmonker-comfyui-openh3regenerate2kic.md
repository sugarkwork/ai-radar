---
name: "ComfyUI Open-H3-Regenerate-2K-IC"
genre: "video-gen"
url: "https://github.com/slmonker/ComfyUI-OpenH3Regenerate2KIC"
flags: ["unverified"]
risk_notes: "顔・口の動き・文字などの保持や、従来方式よりドリフトが少ないという効果はREADMEで独立した比較条件や実測値を確認できない。4KはREADMEで32 GB GPUでも通常は実用的でないとされている。READMEは本リポジトリをコミュニティ実装と説明している。"
repo: "slmonker/ComfyUI-OpenH3Regenerate2KIC"
stars: 60
forks: 5
open_issues: 1
size_kb: 296
language: "Python"
created: "2026-11-09"
updated: "2026-11-09"
archived: false
license: "Apache-2.0"
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/alacheng/status/2120110469801185767"]
fetched_at: "2026-12-08T01:43:21.964087+00:00"
---

# ComfyUI Open-H3-Regenerate-2K-IC

## 出来ること

- README記載のワークフローでは、既存の768P動画をRef2VAの条件入力として使い、H3 VAEと公式3D latent upscaler、HyperFlow・LMS Sharp・IC LoRAを通して2560×1440へ再生成する。T2VA例ではテキストから768P動画を作成してからICで2Kへ精細化する。

## 目的・背景

- MiniMax-H3の動画を高解像度化するComfyUI向けノードと作例ワークフロー。READMEは、上流のNVlabs/Sana Open-H3-Regenerate-2K/IC向けの実装と説明している。独立した効果測定は確認できない。

## 依存関係

- ComfyUIと、README記載のH3用テキストエンコーダー、VAE、latent upscaler、HyperFlow・LMS Sharp・Open-H3 IC LoRAが必要。既存動画からの再生成例では高速H3 VAEデコーダー用のLynnRealH3VAELoaderも使う。T2VA例にはComfyUI-LynnReal、ComfyUI-Spark-H3、ComfyUI-VideoHelperSuiteと、別途MiniMax-H3のハイブリッドチェックポイント、DMAD LoRAが必要。

## 実行条件

- READMEの既存動画向け例は768P動画を入力し、ComfyUIでワークフローを開いて動画を選択し、元のプロンプトを入力して実行する手順。標準出力は2560×1440。1080Pでは解像度を1920×1088、4Kでは3840×2176にするよう記載されている。READMEは4Kを32 GB GPUでは通常実用的でないとし、2Kでもモデルオフロードまたは低VRAM向けattention処理が必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUIの`custom_nodes`へリポジトリをクローンし、ComfyUIを再起動する。
2. 必要なモデルとLoRAをREADME記載の`ComfyUI/models/`以下に配置し、HyperFlow 8-step、LMS Sharp、Open-H3 Regenerate 2K ICの順に読み込む。
3. 768P動画を`ComfyUI/input/`に置き、`workflows/open_h3_regenerate_2k_ic.json`を開く。
4. Load Videoで動画を選び、Open-H3 IC · Official Promptに元のプロンプトを入力して実行する。

## 変更履歴

- 2026-12-08: 初回登録
