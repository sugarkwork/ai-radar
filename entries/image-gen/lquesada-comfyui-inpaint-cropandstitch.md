---
name: "ComfyUI-Inpaint-CropAndStitch"
genre: "image-gen"
url: "https://github.com/lquesada/ComfyUI-Inpaint-CropAndStitch"
repo: "lquesada/ComfyUI-Inpaint-CropAndStitch"
stars: 1242
forks: 85
open_issues: 0
size_kb: 69747
language: "Python"
created: "2024-05-11"
updated: "2026-10-21"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/y_ruo1/status/2137393533124252131"]
fetched_at: "2026-12-28T08:29:14.959289+00:00"
---

# ComfyUI-Inpaint-CropAndStitch

## 出来ること

- ComfyUIに「✂️ Inpaint Crop」と「✂️ Inpaint Stitch」ノードを追加し、マスク領域を切り出して標準的なサンプリングワークフローで処理した画像を元画像へ戻す。READMEは、マスク外の部分を変更せず、ブレンドを自動処理すると説明している。

## 目的・背景

- 画像全体ではなくマスク領域だけを処理し、切り出し時のコンテキスト量や解像度を調整するためのノード。READMEは、全体をサンプリングするより高速になることや、マスク領域の拡大・縮小によって細部を追加したり大きな領域のアーティファクトを避けたりできることを利点として挙げている。これらはREADMEに記載された機能・効果で、独立した実測結果ではない。

## 依存関係

- ComfyUIのカスタムノードとして導入する。FluxのREADME例ではGGUFノードも必要とされ、複数のモデルファイルを所定のComfyUIモデルディレクトリに配置する。

## 実行条件

- READMEにはCPU互換モードとGPUモードの設定が記載されている。GPUモードは入力がメモリに収まる必要があるとされる。対応するComfyUI・Pythonのバージョンや最低ハードウェア要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI-Managerから導入するか、ComfyUIのcustom_nodesディレクトリで公式README記載のgit cloneコマンドを実行する。ワークフローではInpaint Cropでマスク領域を切り出し、出力を任意の標準サンプリング処理へ接続してから、Inpaint Stitchで元画像へ戻す。READMEのベストプラクティスでは、利用モデルに合わせて出力サイズを設定し、マスクが完全に不透明か確認するよう案内している。

## 変更履歴

- 2026-12-28: 初回登録
