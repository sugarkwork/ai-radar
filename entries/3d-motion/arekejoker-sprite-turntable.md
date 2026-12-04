---
name: "Sprite Turntable"
genre: "3d-motion"
url: "https://github.com/Arekejoker/sprite-turntable"
repo: "Arekejoker/sprite-turntable"
license: "MIT"
stars: 289
language: "Python"
created: "2026-11-27"
updated: "2026-11-27"
forks: 40
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 7325
archived: false
flags: ["unverified"]
risk_notes: "READMEではComfyUIとMiniMax H3ノード、Qwen-Image 2.1、SAM 2.1などを使う制作経路を説明していますが、各モデルの配布条件・料金はこの資料から確認できません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2126601994832052247"]
fetched_at: "2026-11-28T19:32:14.248460+00:00"
---

# Sprite Turntable

## 出来ること

- 正面のキャラクター画像を出発点に、360°水平回転の透明PNGを72枚作り、ブラウザーでドラッグ回転・スクロール拡大できる展示ページにする構成です。README記載の完成品は、72枚を内包したオフラインHTMLと、透明PNG一式です。表示は角度に近いPNGを選んでCanvasに描画し、フレーム間の補間は行いません。水平一周の素材で、俯瞰・仰角は含みません。

## 目的・背景

- キャラクターの単一正面画像から、回転して見られる素材とオフライン展示ページを作る手順・実装を示すリポジトリです。READMEは汎用工程と、作例固有の袖口・靴口・輪郭補修を区別しており、別素材では作例固有の補修を省略できると説明しています。

## 依存関係

- PNGから単一HTMLを作る場合はPython 3標準ライブラリのみ。CPUで抠像・輪郭後処理を再実行する場合はPython 3.12、requirements.txt記載のNumPy・SciPy・OpenCV・Pillow、およびFFmpeg。AI生成・追跡から再実行する場合はローカルComfyUI（MiniMax H3ノードを含む）、CUDA PyTorch、SAM 2.1と記載モデル重みが必要です。

## 実行条件

- 完成済みの展示HTMLはデスクトップブラウザーで直接開いてオフライン利用できるとREADMEに記載。PNGからHTMLを生成する場合は、72枚の8-bit RGBA PNGを含むZIPを用意し、リポジトリルートで `python3 tools/export_html.py` を実行します。外置きPNG版はPNGとテンプレートを同じディレクトリに置き、静的サーバーで配信します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 完成品を試すには、README記載のReleasesから `bunny-showcase.html` を取得してデスクトップブラウザーで開きます。素材を使う場合は `bunny-orbit-72-frames.zip` を取得します。独自素材からHTMLを作る場合は、72枚の連番RGBA PNGをZIPにし、`python3 tools/export_html.py --frames 入力ZIP --output 出力HTML` を実行します。

## 変更履歴

- 2026-12-04: 初回登録
