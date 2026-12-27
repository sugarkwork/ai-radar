---
name: "RD Flow 64"
genre: "image-gen"
url: "https://github.com/Retro-Diffusion/rd-flow-64"
repo: "Retro-Diffusion/rd-flow-64"
license: "unknown"
stars: 120
language: "Python"
created: "2026-11-24"
updated: "2026-11-25"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 220
archived: false
flags: ["unverified"]
risk_notes: "モデル重みは非商用利用のみと投稿者が説明。生成画像の商用利用可・AI学習への利用不可という条件も投稿者の説明に基づき、添付READMEの見えている範囲では確認できない。README本文は途中で切れているため、末尾の条件や記載は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131630135245717857"]
fetched_at: "2026-12-27T11:47:24.016321+00:00"
---

# RD Flow 64

## 出来ること

- READMEによると、64×64ピクセル単位で描画し、画像ごとのパレットと透過を扱うテキスト画像生成モデル。透過スプライトまたは全面画像を生成でき、色パレットの固定にも対応する。リポジトリにはWindows・Linux・macOS向け推論コード、ComfyUIカスタムノード、ワークフローが含まれる。README記載のモデルの説明・性能値であり、独立検証はしていない。

## 目的・背景

- READMEは、小規模で用途を絞った画像モデルでピクセルアートを生成するためのプロジェクトと説明している。作者は長く平易な画像説明文がよく機能するとし、文字やレタリングは不得手で、混み合った場面では細部が失われると投稿者が述べている。

## 依存関係

- READMEの導入手順ではPython仮想環境、PyTorch、requirements.txtを使用する。ComfyUI利用時はComfyUIのPython環境で依存関係を導入する。プロンプト拡張にはOllama等のローカルLLM、またはOpenAI互換チャットAPIを利用できる。

## 実行条件

- README記載の条件はPython 3.10〜3.13、空きディスク約8 GB。Windows、Linux、macOS（Apple Silicon）向けの手順がある。推論はCPUでも可能で、GPU利用時はNVIDIA CUDAまたはApple MPSに対応するとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、リポジトリをcloneし、Python仮想環境を作成して有効化し、環境に合ったPyTorchとrequirements.txtを導入した後、`python generate.py "画像の説明文"`を実行する。初回に重みをダウンロードし、64×64 PNG等をoutputs/へ保存する。ComfyUIではcustom_nodes配下へcloneして依存関係を導入し、同梱ワークフローを読み込む。

## 変更履歴

- 2026-12-27: 初回登録
