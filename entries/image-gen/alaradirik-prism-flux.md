---
name: "PRISM-Flux"
genre: "image-gen"
url: "https://github.com/alaradirik/prism-flux"
flags: ["unverified"]
risk_notes: "READMEのインストール手順では clone 先と cd 先のディレクトリ名が一致しない。ベンチマーク値はREADME掲載値で、独立検証は未実施。"
repo: "alaradirik/prism-flux"
stars: 5
forks: 0
open_issues: 0
size_kb: 11473
language: "Python"
created: "2026-12-22"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Machinedelusion/status/2136305180157358464"]
fetched_at: "2026-12-25T04:43:45.267491+00:00"
---

# PRISM-Flux

## 出来ること

- テキストからRGB画像と6種の固有マップを生成する。RGB画像をアルベド、法線、深度、放射照度、粗さ、金属度に分解し、固有マップの一部からRGBをレンダリングする。READMEでは再照明とマスク領域の編集にも対応すると説明している。

## 目的・背景

- PRISMのオープンソース再実装として、FLUX.2-klein-base-4Bを基盤に画像と固有マップを統一的に扱う。再照明では放射照度を変更して再レンダリングする設計。法線はOpenCVカメラ座標系で、OpenGL向けにはY・Z軸の反転が必要と記載されている。

## 依存関係

- FLUX.2-klein-base-4B、Qwen3-4B、FLUX.2 VAEを使用。推論コアはDiffSynth-Studioを基にする。インストールにはrequirements.txtを使用し、Python APIの例ではPyTorchとPillowを使用する。

## 実行条件

- READMEによると、bf16の全重みには24～32 GB以上のGPUを想定。16～24 GB GPU向けにCPUオフロードを案内している。Python API例ではCUDAとtorch.bfloat16を指定。リポジトリとモデル重みはApache 2.0として公開されているとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、作成されたディレクトリで pip install -r requirements.txt を実行する。対話デモは python app.py。画像分解は python inference.py --mode rgb2x --rgb examples/demo_assets/real_woman_cafe/rgb.png --width 688 --height 512 --steps 30 --seed 42 --output_dir outputs/rgb2x --save_raw_npy 。VRAMを抑える場合は --cpu_offload を追加する。

## 変更履歴

- 2026-12-25: 初回登録
