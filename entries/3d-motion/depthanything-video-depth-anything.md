---
name: "Video Depth Anything"
genre: "3d-motion"
url: "https://github.com/DepthAnything/Video-Depth-Anything"
repo: "DepthAnything/Video-Depth-Anything"
stars: 2402
forks: 228
open_issues: 36
size_kb: 7784
language: "Python"
created: "2025-01-21"
updated: "2025-10-07"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/Y0urDumble/status/2134733995405377559"]
fetched_at: "2026-12-21T06:16:18.172656+00:00"
---

# Video Depth Anything

## 出来ること

- 動画から相対深度またはメートル尺度の深度を推定する。Small、Base、Largeのモデルがある。グレースケール、NPZ、EXRでの深度出力を指定できる。実験的ストリーミングでは過去の隠れ状態を再利用する。

## 目的・背景

- Depth Anything V2を基に、長い動画で時間的に一貫した深度を推定する研究実装。作者によると、ストリーミング版はオフライン版より精度が低下し、ScanNetのd1は0.926から0.836に低下する。

## 依存関係

- Pythonの依存パッケージはrequirements.txtから導入する。選択したモデルに対応するチェックポイントをcheckpointsディレクトリに配置する。

## 実行条件

- READMEはPython 3のrun.pyを使用する。既定の推論精度はfp16で、--fp32で変更できる。入力サイズの既定値は518、最大解像度は1280。速度とGPUメモリの掲載値は単一A100 GPUで作者が測定したもの。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/DepthAnything/Video-Depth-Anything` を実行し、`cd Video-Depth-Anything` で移動する。
2. `pip install -r requirements.txt` を実行する。
3. READMEに従い `bash get_weights.sh` で重みを取得する。
4. `python3 run.py --input_video ./assets/example_videos/davis_rollercoaster.mp4 --output_dir ./outputs --encoder vitl` を実行する。メートル尺度の深度には `--metric` を追加する。実験的ストリーミングには `run_streaming.py` を使用する。

## 変更履歴

- 2026-12-21: 初回登録
